## Trex VM/Scapy server
* Install VM using this [manual](https://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)
* Configure VM:
    * Open VM Settings -> Network -> Advanced -> Port forwarding
    * Add VM port forwarding for ports: 4501(async), 4507(scapy-server)
* Update trex:
    * Start VM and connect via ssh: `ssh -p 3022 trex@127.0.0.1`  (password: trex)
    * Update TRex to the latest release
```
    cd /home/trex/
    wget --no-cache http://trex-tgn.cisco.com/trex/release/latest
    tar -xzvf latest
```
* Run TRex server: `(cd /home/trex/v2.* ; sudo ./t-rex-64 -i )`

## Scapy server
* Connect to trex VM via ssh: `ssh -p 3022 trex@127.0.0.1`
* Get latest version of a Scapy Service:
```
sudo yum install -y git
git clone --branch field_engine_support https://github.com/kisel/trex-core.git /home/trex/trex-core
```
* Run scapy server:
```
(cd /home/trex/trex-core/scripts/automation/trex_control_plane/stl/services/scapy_server && python scapy_zmq_server.py -v )
```

## Trex Stateless GUI
Download latest release from [https://github.com/kisel/trex-stateless-gui/releases](https://github.com/kisel/trex-stateless-gui/releases)

You can use Mac/Windows installer (dmg/exe files)