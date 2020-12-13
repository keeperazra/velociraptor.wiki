## Install server

1. `mkdir -p /opt/velociraptor/bin`
2. `cd /opt/velociraptor/bin`
3. `wget https://github.com/Velocidex/velociraptor/releases/download/v0.5.3/velociraptor-v0.5.3-linux-amd64 -o velociraptor`
4. `chmod +x velociraptor`
5. `./velociraptor config generate -i`
    * Install options
    * linux
    * FileBaseDataStore (don't need to use MySQL unless you have 10k+ clients, or a multi-server setup)
    * Datastore directory: `/opt/velociraptor`
    * Self Signed SSL
    * DNS name: `vsrv.sec350.local`
    * Frontend port: 8000
    * GUI port: 8889
    * No Google Domains DynDNS
    * Add a user here
    * Logs dir: `/opt/velociraptor/logs`
    * Outfiles: `server.config.yaml` and `client.config.yaml`
6. `./velociraptor --config server.config.yaml user add MyUserName --role administrator` (if no user added in previous step)
7. Edit server.config.yaml:
```yaml
GUI:
  bind_address: 0.0.0.0 # This allows any connection to the GUI instead of localhost only
```
8. `./velociraptor --config server.config.yaml frontend -v`
9. `./velociraptor --config client.config.yaml client -v`

Then, validate everything is working properly by connecting a web browser to the server. In this case, I can only access it from `https://vsrv.sec350.local`. Once you are sure it works properly,

```bash
./velociraptor --config ~/server.config.yaml debian server
dpkg -i velociraptor_0.5.3_server.deb
./velociraptor --config ~/server.config.yaml debian client
# Install this onto any linux clients
```

### To install a windows client
1. On windows: Download and install `https://github.com/Velocidex/velociraptor/releases/download/v0.5.3/velociraptor-v0.5.3-windows-amd64.msi`
2. Copy the `client.config.yaml` file from the server and place it at `C:Program Files\Velociraptor\Velociraptor.config.yaml`
    * This may need to be done during the install process if the installer reports an issue with starting the service!