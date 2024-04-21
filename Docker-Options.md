## Options for Docker Chameleon.

| Option | Info | Default |
| ------ | ------ | ------ |
| Key | Your password for Chameleon | _null_ |
| Web | Serve Webserver | true |

### Example
```sh
docker run -e key=pasta -e web=false -p 6721:6721 ghcr.io/casseroleprivacy/chameleon
```