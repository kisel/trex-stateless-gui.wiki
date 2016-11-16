## Trex VM/Scapy server
* [VM installation manual](https://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)
* Configure VM:
    * Open VM Settings -> Network -> Advanced -> Port forwarding
    * Add VM port forwarding for ports: 4501(async), 4507(scapy-server)
* Update trex:
    * Start VM and connect via ssh: ssh -p 3022 trex@127.0.0.1 password: trex
    * cd /home/trex/
    * wget --no-cache http://trex-tgn.cisco.com/trex/release/latest
    * tar -xzvf latest
* To run trex sever exexute `(cd v2.* ; sudo ./t-rex-64 -i )` form `/home/trex/` dir

## Scapy server
* Connect to trex VM via ssh
* `sudo iptables -F`
* `cd /home/trex/`
* `mkdir scapy_server`
* `cd /home/trex/scapy_server`
* Install git `sudo yum install -y git`
* Get sources `git clone --branch field_engine_support git@github.com:kisel/trex-core.git ./`
* `cd scripts/automation/trex_control_plane/stl/services/scapy_server`
* Run scapy server `python scapy_zmq_server.py -v`

## Trex Stateless GUI
* Get sources `git clone --branch master git@github.com:kisel/trex-stateless-gui.git`.
* Build a native application using `mvn clean jfx:native -q -DskipTests=true`
* A native installer should be in`[PROJECT_DIR]/target/jfx/native` dir.
