# 1 Install
## 1.1 Install prerequisites and Download the required dependencies.
```
cd ~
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
git clone https://gitlab.eurecom.fr/oai/openairinterface5g ~/MAC_slicing_oai_MR
cd ~/MAC_slicing_oai_MR
git fetch origin
git checkout 2b588dd4540dc6dca79e7e454e705ce243b88c0c

```
### 2.1.2 Build OAI with E2 Agent
```
cd ~/MAC_slicing_oai_MR/cmake_targets/
./build_oai -I 
./build_oai -w USRP --gNB --build-e2 --ninja -C
```

## 2.2 FlexRIC

### 2.2.1 Clone the FlexRIC repository
```
cd 
git clone https://gitlab.eurecom.fr/mosaic5g/flexric flexric
cd flexric/
git checkout 01d85049f5196eec77db315bb68747dd1891b1d9
```
#### 2.2.2 Change the PLMN(line 131) and percentage of PRB for slicing(line 210) for 
```
code ~/flexric/examples/xApp/c/ctrl/xapp_rc_slice_ctrl.c
```
Insert the following into line 131
```
char plmnid_str[] = "00101";
```

### 2.2.2 Build FlexRIC
```
cd 
cd flexric && mkdir build && cd build && cmake .. && make -j8
sudo make install
ctest
```
By default the service model libraries will be installed in the path /usr/local/lib/flexric while the configuration file in /usr/local/etc/flexric.

### 2.2.3 change FlexRIC.conf IP address
```
sudo nano ~/../../usr/local/etc/flexric/flexric.conf
```
Insert the following 
```
[NEAR-RIC]
NEAR_RIC_IP = 192.168.10.15

[XAPP]
DB_DIR = /tmp/
```

### Change the flexric version used by the gNB 
```
~/MAC_slicing_oai_MR/openair2/E2AP/flexeic
git checkout 01d85049f5196eec77db315bb68747dd1891b1d9
```

#### 2.2.4 Configure E2 agent, OAI IP addr, and USRP type
Please, add the following block in OAI's configuration file:
```
code ~/MAC_slicing_oai_MR/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band77.fr1.273PRB.2x2.usrpn300.conf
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
  {ipv4 = "192.168.71.132";} );

  NETWORK_INTERFACES :
  {
    GNB_IPV4_ADDRESS_FOR_NG_AMF              = "192.168.10.15";
    GNB_IPV4_ADDRESS_FOR_NGU                 = "192.168.10.15";
    GNB_PORT_FOR_S1U                         = 2152; # Spec 2152
  }

}
);
```

# 3. 5G CN setup 
I am using this tutorial 

[5G CN toturial](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/doc/NR_SA_Tutorial_OAI_CN5G.md?ref_type=heads)

```
cd ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/
docker compose pull
```
Change all xxx.xxx.70.xxx to xxx.xxx.71.xxx and 127.0.0.1 to 192.168.10.15 in 

```
code ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/conf/config.yaml
```
```
code ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/docker-compose.yaml
```
# 4. Testing 
## 4.1 Start core Network
```
cd ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/
docker compose up -d
```
Wait a few seconds.
comfirm it is set up correct 

```
cd ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/
docker compose ps -a
```
Monitor AMF
```
docker logs oai-upf -f
```

## 4.2 Start gNB
in a new terminal 
```
cd ~/MAC_slicing_oai_MR/cmake_targets/ran_build/build
sudo ./nr-softmodem -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band77.fr1.273PRB.2x2.usrpn300.conf --sa --usrp-tx-thread-config 1

```
## 4.3 start flexric
In a new terminal 

## 4.4 Connect COST UE
Set up the UE as [How-to-setup-UE,-from-SIMcard-to-the-internet](https://github.com/Apbk20/OpenAirInterface_Notes/wiki/How-to-setup-UE,-from-SIMcard-to-the-internet)

```
cd ~/flexric/build/examples/ 
./ric/nearRT-RIC
```

# Error code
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