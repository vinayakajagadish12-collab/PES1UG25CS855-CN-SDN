# 🚀 SDN Path Tracing Tool -- Complete Code & Commands

## 👤 Author

Vinayaka Jagadish\
SRN: PES1UG25CS855

------------------------------------------------------------------------

# 📌 1. Ryu Controller Code (vinayak.py)

``` python
from ryu.base import app_manager
from ryu.controller import ofp_event
from ryu.controller.handler import MAIN_DISPATCHER, CONFIG_DISPATCHER, set_ev_cls
from ryu.ofproto import ofproto_v1_3
from ryu.lib.packet import packet, ethernet

class PathTracer(app_manager.RyuApp):
    OFP_VERSIONS = [ofproto_v1_3.OFP_VERSION]

    def __init__(self, *args, **kwargs):
        super(PathTracer, self).__init__(*args, **kwargs)
        self.mac_to_port = {}
        self.paths = {}

    @set_ev_cls(ofp_event.EventOFPSwitchFeatures, CONFIG_DISPATCHER)
    def switch_features_handler(self, ev):
        datapath = ev.msg.datapath
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser

        match = parser.OFPMatch()
        actions = [parser.OFPActionOutput(ofproto.OFPP_CONTROLLER,
                                          ofproto.OFPCML_NO_BUFFER)]
        self.add_flow(datapath, 0, match, actions)

    def add_flow(self, datapath, priority, match, actions):
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser

        inst = [parser.OFPInstructionActions(ofproto.OFPIT_APPLY_ACTIONS,
                                             actions)]
        mod = parser.OFPFlowMod(datapath=datapath, priority=priority,
                               match=match, instructions=inst)
        datapath.send_msg(mod)

    @set_ev_cls(ofp_event.EventOFPPacketIn, MAIN_DISPATCHER)
    def _packet_in_handler(self, ev):
        msg = ev.msg
        datapath = msg.datapath
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser
        dpid = datapath.id

        pkt = packet.Packet(msg.data)
        eth = pkt.get_protocol(ethernet.ethernet)

        src = eth.src
        dst = eth.dst

        self.mac_to_port.setdefault(dpid, {})
        self.mac_to_port[dpid][src] = msg.match['in_port']

        if dst in self.mac_to_port[dpid]:
            out_port = self.mac_to_port[dpid][dst]
        else:
            out_port = ofproto.OFPP_FLOOD

        actions = [parser.OFPActionOutput(out_port)]

        # Path tracing
        if src not in self.paths:
            self.paths[src] = []
        self.paths[src].append(dpid)

        print("="*40)
        print(f"Packet Source : {src}")
        print(f"Packet Dest   : {dst}")
        print(f"Current Switch: {dpid}")
        print(f"Input Port    : {msg.match['in_port']}")
        print(f"Path Taken    : {' -> '.join(map(str, self.paths[src]))}")

        match = parser.OFPMatch(in_port=msg.match['in_port'],
                               eth_dst=dst, eth_src=src)

        if out_port != ofproto.OFPP_FLOOD:
            self.add_flow(datapath, 1, match, actions)

        out = parser.OFPPacketOut(datapath=datapath,
                                 buffer_id=msg.buffer_id,
                                 in_port=msg.match['in_port'],
                                 actions=actions,
                                 data=msg.data)
        datapath.send_msg(out)
```

------------------------------------------------------------------------

# 📌 2. Run Commands

## ▶️ Step 1: Start Ryu Controller

``` bash
cd /app
PYTHONPATH=. ryu-manager vinayak.py
```

------------------------------------------------------------------------

## ▶️ Step 2: Start Mininet

``` bash
sudo mn --topo linear,3 --controller remote
```

------------------------------------------------------------------------

## ▶️ Step 3: Test Connectivity

``` bash
mininet> pingall
```

------------------------------------------------------------------------

## ▶️ Step 4: Bandwidth Test

``` bash
mininet> h1 iperf -s &
mininet> h2 iperf -c h1
```

------------------------------------------------------------------------

## ▶️ Step 5: Exit

``` bash
mininet> exit
```

------------------------------------------------------------------------

# 📌 3. Docker Command (Optional)

``` bash
sudo docker run -it --rm --privileged --network host -v /home/$USER:/app osrg/ryu
```

------------------------------------------------------------------------

# 📌 4. Expected Output

``` bash
Packet Source : xx:xx:xx
Packet Dest   : xx:xx:xx
Current Switch: 2
Path Taken    : 2 -> 3 -> 1
```

------------------------------------------------------------------------

# 🎯 Done

This single file contains: ✔ Controller Code\
✔ All Commands\
✔ Testing Steps

Ready for submission 🚀
