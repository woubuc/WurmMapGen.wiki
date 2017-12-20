# WurmMapGen

### Installation
- Download the [latest release](https://github.com/Garrett92/WurmMapGen/releases/latest)
- Extract the downloaded archive
- Adjust the [[properties file|Configuration]]
- Run WurmMapGen.jar

### Serving the interactive map files
To view the map, serve the output files from a webserver like Apache. PHP support on this webserver is not necessary, unless you enable realtime markers (see [[configuration|Configuration]]). Opening the index.html file in your file browser may not work across all browsers due to implementation differences.

For a fast, secure and lightweight web server, I recommend [Caddy](https://caddyserver.com).