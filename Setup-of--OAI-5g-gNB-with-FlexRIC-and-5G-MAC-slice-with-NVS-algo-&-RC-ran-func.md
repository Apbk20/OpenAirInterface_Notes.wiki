```
vinicius.fonsecaesilva@univ-eiffel.fr
```
# 1 Install 
## 1.1 Install prerequisites and Download the required dependencies.

```
git clone https://github.com/swig/swig.git
cd swig
git checkout release-4.1 
./autogen.sh
./configure --prefix=/usr/
make -j8
make install
sudo apt install libsctp-dev python3.8 cmake-curses-gui libpcre2-dev python3-dev
```
# 2. Deployment
## 2.1 OAI RAN

### 2.1.1 Clone the OAI repository brance rebased-5g-nvs-rc-rf
```
git clone https://gitlab.eurecom.fr/oai/openairinterface5g ~/MR_5GNR_SLicing/oai
cd ~/MR_5GNR_SLicing/oai
git fetch origin
git checkout -b 'rebased-5g-nvs-rc-rf' 'origin/rebased-5g-nvs-rc-rf'
```
### 2.1.2 Build OAI with E2 Agent

By default, OAI will build the E2 Agent with E2AP v2 and KPM v2. If you want a different version, edit the variable E2AP_VERSION and KPM_VERSION at OAI's CMakeLists.txt file.

```
cd ~/MR_5GNR_SLicing/oai/cmake_targets/
./build_oai -I 
./build_oai -w USRP --gNB --build-e2 --ninja -C
```

### Change the flexric version used by the gNB 
```
~/MR_5GNR_SLicing/oai/openair2/E2AP/flexeic
git checkout 1f04cc558ebc8da9de6a620762bc02f5db4ecb4a
```


## 2.2 FlexRIC

By default, FlexRIC will build the nearRT-RIC with E2AP v2 and KPM v2. If you want a different version, edit the variable E2AP_VERSION and KPM_VERSION at FlexRIC's CMakeLists.txt file. Note that OAI's and FlexRIC's E2AP_VERSION and KPM_VERSION need to match due to O-RAN incompatibilities among versions.


### 2.2.1 Clone the FlexRIC repository
```
git clone https://gitlab.eurecom.fr/mosaic5g/flexric flexric
cd flexric/
git checkout 1f04cc558ebc8da9de6a620762bc02f5db4ecb4a
```
### 2.2.2 Build FlexRIC
```
cd flexric && mkdir build && cd build && cmake .. && make -j8
sudo make install
ctest
```
By default the service model libraries will be installed in the path /usr/local/lib/flexric while the configuration file in /usr/local/etc/flexric.

### 2.2.3 change FlexRIC.conf IP address
```
sudo nano ~/../../usr/local/etc/flexric/flexric.conf
```

In order to configure E2 agent, please, add the following block in OAI's configuration file:
```
code ~/MR_5GNR_SLicing/oai/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band77.fr1.273PRB.2x2.usrpn300.conf
```
```
e2_agent = {
  near_ric_ip_addr = "192.168.10.15";
  sm_dir = "/usr/local/lib/flexric/"
}
```
And change the IP of AMF and RU USRP to X30xx
```
RUs = (
{
  local_rf       = "yes"
  nb_tx          = 2;
  nb_rx          = 2;
  att_tx         = 0;
  att_rx         = 0;
  bands          = [77];
  max_pdschReferenceSignalPower = -27;
  max_rxgain                    = 75;
  eNB_instances  = [0];
  ##beamforming 1x2 matrix: 1 layer x 2 antennas
  bf_weights = [0x00007fff, 0x0000];
  #clock_src = "internal";
#  sdr_addrs = "addr=192.168.20.2,clock_source=internal,time_source=internal"
  sdr_addrs = "type=n3xx";
  clock_src = "internal";
}
);
```
```
  ////////// AMF parameters:
  amf_ip_address = (
  {
    ipv4       = "192.168.71.132";
    ipv6       = "192:168:30::17";
    active     = "yes";
    preference = "ipv4";
  }
  );

  NETWORK_INTERFACES :
  {
    GNB_INTERFACE_NAME_FOR_NG_AMF            = "enx3c18a02356b3";
    GNB_IPV4_ADDRESS_FOR_NG_AMF              = "192.168.10.15";
    GNB_INTERFACE_NAME_FOR_NGU               = "enx3c18a02356b3";
    GNB_IPV4_ADDRESS_FOR_NGU                 = "192.168.10.15";
    GNB_PORT_FOR_S1U                         = 2152; # Spec 2152
  }

}
);
```
# Start gNB
```
cd ~/MR_5GNR_SLicing/oai/cmake_targets/ran_build/build
sudo ./nr-softmodem -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band77.fr1.273PRB.2x2.usrpn300.conf --sa --usrp-tx-thread-config 1
```


# start 5G CN
I am using this tutorial 

[5G CN toturial](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/doc/NR_SA_Tutorial_OAI_CN5G.md?ref_type=heads)

```
cd ~/oai-cn5g

```

```
docker
```


ERROR
```
(base) orandesktop2@orandesktop2-ThinkStation-P520:~/flexric/build/examples/xApp/c/ctrl$ ./xapp_rc_slice_ctrl
[UTIL]: Setting the config -c file to /usr/local/etc/flexric/flexric.conf
[UTIL]: Setting path -p for the shared libraries to /usr/local/lib/flexric/
[xAapp]: Initializing ... 
[xApp]: nearRT-RIC IP Address = 192.168.10.15, PORT = 36422
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libgtp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libmac_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libtc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libslice_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libpdcp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librlc_sm.so 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 2 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 3 with def = ORAN-E2SM-RC 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
[xApp]: DB filename = /tmp/xapp_db_1721297654081141 
 [xApp]: E42 SETUP-REQUEST tx
[E2AP]: Resending Setup Request after timeout
[E2AP]: Resending Setup Request after timeout
[E2AP]: Resending Setup Request after timeout
[E2AP]: Resending Setup Request after timeout
^C
[xApp]:Abruptly ending with signal number = 2
[E2AP]: Resending Setup Request after timeout
[xApp]: Sucessfully stopped 
```
```
base) orandesktop2@orandesktop2-ThinkStation-P520:~/flexric/build/examples$ ./ric/nearRT-RIC
[UTIL]: Setting the config -c file to /usr/local/etc/flexric/flexric.conf
[UTIL]: Setting path -p for the shared libraries to /usr/local/lib/flexric/
[NEAR-RIC]: nearRT-RIC IP Address = 192.168.10.15, PORT = 36421
[NEAR-RIC]: Initializing 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 2 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 3 with def = ORAN-E2SM-RC 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
[iApp]: Initializing ... 
[iApp]: nearRT-RIC IP Address = 192.168.10.15, PORT = 36422
[NEAR-RIC]: Initializing Task Manager with 2 threads 
[iApp]: E42 SETUP-REQUEST rx
[iApp]: E42 SETUP-RESPONSE tx
nearRT-RIC: /home/orandesktop2/flexric/src/lib/e2ap/v2_03/enc/e2ap_msg_enc_asn.c:3165: e2ap_enc_e42_setup_response_asn_pdu: Assertion `sr->len_e2_nodes_conn > 0 && "No global node conected??"' failed.
Aborted (core dumped)
```


