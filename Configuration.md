Configuration can be done via environment variables or a YAML file.

| Key                    | Description                                                                                                  | Default     |
|------------------------|--------------------------------------------------------------------------------------------------------------|-------------|
| DATABASE               | A path to the SQLite database or a DB URL (e.g. `postgres://postgres:pass@db.host:5432/somedb`)              | `mihari.db` |
| BINARYEDGE_API_KEY     | BinaryEdge API key                                                                                           |             |
| CENSYS_ID              | Censys API ID                                                                                                |             |
| CENSYS_SECRET          | Censys secret                                                                                                |             |
| CIRCL_PASSIVE_PASSWORD | CIRCL passive DNS/SSL password                                                                               |             |
| CIRCL_PASSIVE_USERNAME | CIRCL passive DNS/SSL username                                                                               |             |
| MISP_API_ENDPOINT      | MISP URL                                                                                                     |             |
| MISP_API_KEY           | MISP API key                                                                                                 |             |
| ONYPHE_API_KEY         | Onyphe API key                                                                                               |             |
| OTX_API_KEY            | OTX API key                                                                                                  |             |
| PASSIVETOTAL_API_KEY   | PassiveTotal API key                                                                                         |             |
| PASSIVETOTAL_USERNAME  | PassiveTotal username                                                                                        |             |
| PULSEDIVE_API_KEY      | Pulsedive API key                                                                                            |             |
| SECURITYTRAILS_API_KEY | SecurityTrails API key                                                                                       |             |
| SHODAN_API_KEY         | Shodan API key                                                                                               |             |
| SLACK_CHANNEL          | Slack channel name                                                                                           | `#general`  |
| SLACK_WEBHOOK_URL      | Slack Webhook URL                                                                                            |             |
| SPYSE_API_KEY          | Spyse API key                                                                                                |             |
| THEHIVE_API_ENDPOINT   | TheHive URL                                                                                                  |             |
| THEHIVE_API_KEY        | TheHive API key                                                                                              |             |
| URLSCAN_API_KEY        | urlscan.io API key                                                                                           |             |
| VIRUSTOTAL_API_KEY     | VirusTotal API key                                                                                           |             |
| ZOOMEYE_API_KEY        | ZoomEye API key                                                                                              |             |
| WEBHOOK_URL            | Webhook URL                                                                                                  |             |
| WEBHOOK_USE_JSON_BODY  | Whether to make a POST request with JSON body. If not make a POST request with form data. `true` or `false`. |             |

Also, you can use a YAML file for configuration instead of using environment variables,

```bash
mihari virustotal 1.1.1.1 --config /path/to/yaml.yml
```

The YAML file should be a YAML hash like below:

```yaml
database: /tmp/mihari.db
thehive_api_endpoint: https://localhost
thehive_api_key: foo
virustotal_api_key: foo
```