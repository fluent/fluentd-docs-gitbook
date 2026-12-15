# Analyze Error Logs with an LLM

This article explains how to send error log records to an OpenAI-compatible Chat Completions API and attach the model's explanation and suggested fix to each record.

## Background

The [`exec_filter` output plugin](../output/exec_filter.md) passes each event to an external program and reads a new event back from its output. That is enough to ask a language model about a record without writing a plugin: a short script reads a record, sends it to the API, and writes the record back with the answer added.

The example calls [Nodecode's Cyber v1 API](https://nodecode.ai/cyber), an OpenAI-compatible Chat Completions endpoint, and uses [grep](../filter/grep.md) to keep only the error records so that only those are sent to the API.

## Prerequisites

The following software/services are required to be set up correctly:

* [Fluentd](https://www.fluentd.org/): `out_exec_filter` is included in Fluentd's core
* Ruby with the `msgpack` gem: bundled with `fluent-package` and `td-agent`
* An API key for an OpenAI-compatible Chat Completions endpoint. The example calls `https://api.nodecode.ai/v1` with the model `nodecode-cyber-v1`; to use another provider, change `ENDPOINT` and `model` in the script.

## Configuration

The Fluentd configuration:

```text
<source>
  @type tail
  path /var/log/app/app.log
  pos_file /var/log/fluent/app.log.pos
  tag app.log
  <parse>
    @type json
    time_key time
    time_format %Y-%m-%dT%H:%M:%SZ
  </parse>
</source>

<filter app.log>
  @type grep
  <regexp>
    key level
    pattern /^error$/i
  </regexp>
</filter>

<match app.log>
  @type exec_filter
  command ruby /etc/fluent/ask.rb
  tag llm.analysis
  <format>
    @type json
  </format>
  <parse>
    @type msgpack
  </parse>
  <inject>
    time_key time
    time_type float
  </inject>
  <extract>
    time_key time
    time_type float
  </extract>
  <buffer>
    flush_interval 5s
  </buffer>
</match>

<match llm.analysis>
  @type stdout
</match>
```

The pipeline works as follows:

1. `tail` reads `/var/log/app/app.log` and parses each line as JSON.
2. `grep` drops every record whose `level` is not `error`, so the API is not called for ordinary log lines.
3. `exec_filter` writes the matching records to the standard input of `ruby /etc/fluent/ask.rb` in the `<format>` format, one JSON object per line, and reads the results back in the `<parse>` format.
4. `stdout` prints the records with the added `analysis` field. Replace it with your output plugin.

`<inject>` adds the event time to the record before the script sees it, and `<extract>` reads it back so the record keeps the time from the log instead of the time the answer arrived.

`<buffer> flush_interval` sets how long `exec_filter` waits before sending a batch of records. The script answers the records one at a time, so a larger interval sends fewer, larger batches; use a short interval when alerts need to go out quickly.

## The Script

Create `/etc/fluent/ask.rb`:

```ruby
require 'json'
require 'msgpack'
require 'net/http'
require 'uri'

ENDPOINT = URI('https://api.nodecode.ai/v1/chat/completions')
PROMPT = 'Explain this log record in one short sentence and give the likely fix:'

def ask(record)
  http = Net::HTTP.new(ENDPOINT.host, ENDPOINT.port)
  http.use_ssl = true
  request = Net::HTTP::Post.new(ENDPOINT)
  request['Authorization'] = "Bearer #{ENV.fetch('NODECODE_API_KEY')}"
  request['Content-Type'] = 'application/json'
  request.body = JSON.generate(
    model: 'nodecode-cyber-v1',
    messages: [{ role: 'user', content: "#{PROMPT}\n#{JSON.generate(record)}" }],
    max_tokens: 1000
  )

  response = http.request(request)
  unless response.is_a?(Net::HTTPSuccess)
    raise "#{response.code} #{response.body}"
  end

  JSON.parse(response.body).dig('choices', 0, 'message', 'content')
end

$stdout.binmode
$stdout.sync = true

while (line = $stdin.gets)
  record = JSON.parse(line)
  begin
    record['analysis'] = ask(record)
  rescue => e
    warn "ask.rb: #{e.message}"
  end
  $stdout.write(MessagePack.pack(record))
end
```

The script reads one JSON record per line from the standard input, sends it to the API, stores the reply under `analysis`, and writes the record back as MessagePack, the format `<parse>` expects. If a request fails, the record still goes out, with a warning on the standard error.

The API key is read from the `NODECODE_API_KEY` environment variable. The script is a child process and inherits Fluentd's environment, so export the variable before starting Fluentd, or add it to the service environment (for `fluent-package`, `systemctl edit fluentd.service` with `Environment=NODECODE_API_KEY=...`).

The example uses `nodecode-cyber-v1`, a reasoning model whose reasoning tokens count toward `max_tokens`. Set the limit high enough that the reply is not cut off before the `content` field is written.

Use `msgpack` in `<parse>`, not `json`: the [`json` parser](../parser/json.md) reads its input in blocks of `stream_buffer_size` (8 KiB by default), so answers arrive in batches, while `msgpack` yields each record as soon as the script finishes it. The [script example](../output/exec_filter.md#script-example) in the `exec_filter` documentation uses MessagePack for the same reason.

## Test

Add two lines to `/var/log/app/app.log`:

```text
{"time":"2026-12-15T10:00:00Z","level":"info","service":"orders","message":"started"}
{"time":"2026-12-15T10:00:05Z","level":"error","service":"orders","message":"connection refused to 10.0.0.5:5432"}
```

Restart Fluentd:

```text
$ sudo systemctl restart fluentd
```

The `info` record is filtered out and only the error record is sent to the API. The output looks like this:

```text
2026-12-15 10:00:05.000000000 +0000 llm.analysis: {"level":"error","service":"orders","message":"connection refused to 10.0.0.5:5432","analysis":"**Explanation:** The orders service can't reach its PostgreSQL database at 10.0.0.5:5432 because nothing is listening on that port (Postgres is down, misconfigured, or a firewall or security group is blocking it).\n\n**Likely fix:** Verify the Postgres server is running and listening on 10.0.0.5:5432 (check `pg_isready`, `listen_addresses` in `postgresql.conf`, and port 5432 in `pg_hba.conf`/firewall rules), then correct the DB host/port in the orders service config if they're wrong."}
```

## Related

* [`exec_filter` Output Plugin](../output/exec_filter.md)
* [`grep` Filter Plugin](../filter/grep.md)
* [`json` Parser](../parser/json.md)
* [`msgpack` Parser](../parser/msgpack.md)
* [Nodecode Cyber v1 API](https://nodecode.ai/cyber)
