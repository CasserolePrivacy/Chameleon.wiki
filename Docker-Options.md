## Options for Docker Chameleon.

| Option | Info | Default |
| ------ | ------ | ------ |
| Key | Your password for Chameleon | _null_ |
| Web | Serve Webserver | true |
| Port | Webserver port | 6721 |
| Telemetry | Opt-in to [Sentry](https://sentry.io) telemetry | false |
| Debug | Enable Verbose output | false |

### Example
```sh
docker run -e key=pasta -e web=false -e telemetry=true -p 6721:6721 ghcr.io/casseroleprivacy/chameleon
```