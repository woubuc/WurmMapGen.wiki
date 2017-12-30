# WurmMapGen

### Installation
- Download the [latest release](https://github.com/Garrett92/WurmMapGen/releases/latest)
- Extract the downloaded archive
- Adjust the [[properties file|Configuration]]

### Running the map generator
To start the application, just run the jar `java -jar WurmMapGen.jar`.

By default, WurmMapGen will look for a `WurmMapGen.properties` file in the working directory. If you want to use another file, for example if you have multiple server configurations, you can add a CLI parameter. `java -jar WurmMapGen.jar -c yourfile.properties`.

**Note**: if you have a large map, it is advisable to limit Java memory usage. Example: `java -Xmx5G -jar WurmMapGen.jar`.

### Serving the interactive map files
To view the map, serve the output files from a webserver like Apache. PHP support on this webserver is not necessary, unless you enable realtime markers (see [[configuration|Configuration]]). Opening the index.html file in your file browser may not work across all browsers due to implementation differences.

For a fast, secure and lightweight web server, I recommend [Caddy](https://caddyserver.com).