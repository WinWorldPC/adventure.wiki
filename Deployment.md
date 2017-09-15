1. Ensure MariaDB is running and has the library tables.

2. Clone adventure's repository into a directory of your choosing.

3. Restore the npm packages in the application directory.

4. Create a config file (NOT controlled by the repository) to match your MariaDB credentials, as well as other options. You can point the res/pages/views directories to somewhere else that has the custom design you wish; the included ones are very primitive and primarily intended for ease of prototyping and debugging.

5. Optionally, consider setting up an init script or unit file to manage adventure as a service. A template for a systemd unit file is included in `adventure/deploy`.

6. While you could run standalone, it's strongly recommended that you run adventure behind a reverse proxy like nginx, which can set up useful things route mappings, TLS, and caching.