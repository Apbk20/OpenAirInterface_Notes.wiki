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
cd ~/flexric && mkdir build && cd build && cmake .. && make -j8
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
```
cd ~/flexric/build/examples/ 
./ric/nearRT-RIC
```

## 4.4 Connect COST UE
Set up the UE as [How-to-setup-UE,-from-SIMcard-to-the-internet](https://github.com/Apbk20/OpenAirInterface_Notes/wiki/How-to-setup-UE,-from-SIMcard-to-the-internet)


## Error code
```
[NR_MAC]   [E2-Agent]: RC CONTROL rx, RIC Style Type 2, Action ID 6
[NR_MAC]   Add default DL slice id 99, label default, sst 0, sd 0, slice sched algo NVS_CAPACITY, pct_reserved 0.05, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   configure slice 0, label SST1SD1, Dedicated_PRB_Policy_Ratio 70
[NR_MAC]   add DL slice id 1, label SST1SD1, slice sched algo NVS_CAPACITY, pct_reserved 0.66, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   Failed matching UE rnti 2cf0 with current slice (sst 1, sd 1), might lost user plane data
[NR_MAC]   configure slice 1, label SST1SD5, Dedicated_PRB_Policy_Ratio 30
[NR_MAC]   add DL slice id 2, label SST1SD5, slice sched algo NVS_CAPACITY, pct_reserved 0.28, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   Failed matching UE rnti 2cf0 with current slice (sst 1, sd 5), might lost user plane data
[E2-AGENT]: CONTROL ACKNOWLEDGE tx
UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 256.0
UE RNTI 2cf0 CU-UE-ID 2 in-sync PH 29 dB PCMAX 21 dBm, average RSRP -73 (16 meas)
UE 2cf0: CQI 14, RI 1, PMI (0,3)
UE 2cf0: UL-RI 2, TPMI 0
UE 2cf0: dlsch_rounds 3304/19/4/1, dlsch_errors 0, pucch0_DTX 2, BLER 0.00000 MCS (1) 8
UE 2cf0: ulsch_rounds 3244/1635/32/31, ulsch_errors 28, ulsch_DTX 51, BLER 0.38105 MCS (1) 6
UE 2cf0: MAC:    TX         586135 RX         887559 bytes
UE 2cf0: LCID 1: TX           7756 RX           7411 bytes
UE 2cf0: LCID 2: TX              3 RX             25 bytes
UE 2cf0: LCID 4: TX            786 RX            563 bytes

[NR_MAC]   Invalid timing advance offset for RNTI 2cf0
[NR_MAC]   Invalid timing advance offset for RNTI 2cf0
[NR_MAC]   Invalid timing advance offset for RNTI 2cf0
[NR_MAC]   UE 2cf0: reported RSRP index 9 invalid
[NR_MAC]   UE 2cf0: reported RSRP index 9 invalid
[NR_PHY]   [RAPROC] 299.19 Initiating RA procedure with preamble 60, energy 51.0 dB (I0 82, thres 120), delay 6 start symbol 0 freq index 0
[NR_MAC]   299.19 UE RA-RNTI 010b TC-RNTI b0cf: Activating RA process index 0
[NR_MAC]   UE b0cf: 300.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 60
[NR_MAC]   UE b0cf: Msg3 scheduled at 300.17 (300.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0xb0cf
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0xb0cf received correctly, adding UE MAC Context RNTI 0xb0cf
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Setting NSSAI sst: 0, sd: 0 for SRB: 1
[NR_MAC]   Matched slice, Add UE rnti 0xb0cf to slice idx 0, sst 0, sd 0
[RLC]   Activated srb0 for UE 45263
[RLC]   Added srb 1 to UE 45263
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xb0cf (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0xb0cf (ignore this warning for RA)
[NR_RRC]   Decoding CCCH: RNTI b0cf, payload_size 6
[NR_RRC]   Accept Reestablishment Request UE physCellId 0 cause Other Failure
[NR_MAC]   NR band duplex spacing is 0 KHz (nr_bandtable[35].band = 77)
[NR_RRC]   Reestablishment update key pci=0, earfcn_dl=663264
[NR_RRC]   [RAPROC] UE b0cf Logical Channel DL-DCCH, Generating NR_RRCReestablishment (bytes 2)
[NR_RRC]   Set PDCP security UE 2 RNTI b0cf nca 0 nia 2 in RRCReestablishment
[PDCP]   SRB 1 re-established
[PDCP]   SRB 2 re-established
[E1AP]   UE 2: updating PDU session ID 1 (1 bearers)
[PDCP]   DRB 1 re-established
[NR_MAC]   No CU UE ID stored for UE RNTI b0cf, adding CU UE ID 2
[NR_MAC]   Remove NR rnti 0x2cf0
[RLC]   Remove UE 45263
[RLC]   Update old UE ID 11504 context to ID 45263
[RRC]   UE 2: PDU session ID 1 modified 1 bearers
[NR_MAC]   UE b0cf Generate msg4: feedback at  301.17, payload 21 bytes, next state WAIT_Msg4_ACK
[NR_MAC]   handle_nr_uci_pucch_0_1(): unknown RNTI 2cf0 in PUCCH UCI
[NR_MAC]   no RA proc for RNTI 0x2cf0 in Msg3/PUSCH
[NR_MAC]   (UE RNTI 0xb0cf) Received Ack of RA-Msg4. CBRA procedure succeeded!
[NR_PHY]   [RAPROC] 315.19 Initiating RA procedure with preamble 40, energy 51.0 dB (I0 80, thres 120), delay 6 start symbol 0 freq index 0
[NR_MAC]   315.19 UE RA-RNTI 010b TC-RNTI 6eab: Activating RA process index 0
[NR_MAC]   UE 6eab: 316.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 40
[NR_MAC]   UE 6eab: Msg3 scheduled at 316.17 (316.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0x6eab
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0x6eab received correctly, adding UE MAC Context RNTI 0x6eab
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xb0cf (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0x6eab (ignore this warning for RA)
[NR_MAC]   UE b0cf Generate msg4: feedback at  319. 8, payload 21 bytes, next state WAIT_Msg4_ACK
[NR_MAC]   (UE RNTI 0xb0cf) Received Ack of RA-Msg4. CBRA procedure succeeded!
[NR_PHY]   [RAPROC] 323.19 Initiating RA procedure with preamble 42, energy 51.0 dB (I0 92, thres 120), delay 6 start symbol 0 freq index 0
[NR_MAC]   323.19 UE RA-RNTI 010b TC-RNTI a0e6: Activating RA process index 0
[NR_MAC]   UE a0e6: 324.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 42
[NR_MAC]   UE a0e6: Msg3 scheduled at 324.17 (324.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0xa0e6
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0xa0e6 received correctly, adding UE MAC Context RNTI 0xa0e6
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xb0cf (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0xa0e6 (ignore this warning for RA)
[RLC]   Remove UE 28331
[RLC]   Warning: ue 28331 not found
[NR_MAC]   Remove NR rnti 0x6eab
[NR_MAC]   (331.3) RA Contention Resolution timer expired for UE 0xb0cf, RA procedure failed...
[RLC]   Remove UE 45263
[NR_MAC]   Remove NR rnti 0xb0cf
corrupted size vs. prev_size in fastbins
Aborted
```

## Error 2
[Error-2](https://github.com/Apbk20/OpenAirInterface_Notes/blob/main/Error-2.txt)

# Attempt to fix error
## only one slice 
change the following in line 195 - 219
```
static
void gen_rrm_policy_ratio_list(seq_ran_param_t* RRM_Policy_Ratio_List)
{
  int num_slice = 1;
  // seq_ran_param_t* RRM_Policy_Ratio_List =  &dst.ran_param[0];
  RRM_Policy_Ratio_List->ran_param_id = RRM_Policy_Ratio_List_8_4_3_6;
  RRM_Policy_Ratio_List->ran_param_val.type = LIST_RAN_PARAMETER_VAL_TYPE;
  RRM_Policy_Ratio_List->ran_param_val.lst = calloc(1, sizeof(ran_param_list_t));
  assert(RRM_Policy_Ratio_List->ran_param_val.lst != NULL && "Memory exhausted");
  RRM_Policy_Ratio_List->ran_param_val.lst->sz_lst_ran_param = num_slice;
  RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param = calloc(num_slice, sizeof(lst_ran_param_t));
  assert(RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param != NULL && "Memory exhausted");

  const char* sst_str[] = {"1", "1"};
  const char* sd_str[] = {"1", "5"};
  int dedicated_ratio_prb[] = {70, 30};
  for (int i = 0; i < num_slice; i++) {
    gen_rrm_policy_ratio_group(&RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param[i],
                               sst_str[i],
                               sd_str[i],
                               0, dedicated_ratio_prb[i], 0);
  }

  return;
}
```
to 
```
static
void gen_rrm_policy_ratio_list(seq_ran_param_t* RRM_Policy_Ratio_List)
{
  int num_slice = 1;
  // seq_ran_param_t* RRM_Policy_Ratio_List =  &dst.ran_param[0];
  RRM_Policy_Ratio_List->ran_param_id = RRM_Policy_Ratio_List_8_4_3_6;
  RRM_Policy_Ratio_List->ran_param_val.type = LIST_RAN_PARAMETER_VAL_TYPE;
  RRM_Policy_Ratio_List->ran_param_val.lst = calloc(1, sizeof(ran_param_list_t));
  assert(RRM_Policy_Ratio_List->ran_param_val.lst != NULL && "Memory exhausted");
  RRM_Policy_Ratio_List->ran_param_val.lst->sz_lst_ran_param = num_slice;
  RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param = calloc(num_slice, sizeof(lst_ran_param_t));
  assert(RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param != NULL && "Memory exhausted");

  const char* sst_str[] = {"1"};
  const char* sd_str[] = {"1"};
  int dedicated_ratio_prb[] = {70};
  for (int i = 0; i < num_slice; i++) {
    gen_rrm_policy_ratio_group(&RRM_Policy_Ratio_List->ran_param_val.lst->lst_ran_param[i],
                               sst_str[i],
                               sd_str[i],
                               0, dedicated_ratio_prb[i], 0);
  }

  return;
}
```
### 2.2.2 Build FlexRIC
```
cd ~/flexric && mkdir build && cd build && cmake .. && make -j8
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

