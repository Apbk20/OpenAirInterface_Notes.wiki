# 1 Install
## 1.1 Install prerequisites and Download the required dependencies.
```
cd ~
git clone https://github.com/swig/swig.git
cd swig
git checkout release-4.1 
./autogen.sh
./configure --prefix=/usr/
make -j 8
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
cd ~/flexric && mkdir build && cd build && cmake .. && make -j 8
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


## 4.4.1 Error code UE connected befor xApp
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

## Error 4.4.2 UE connected after xApp
[Error-2](https://github.com/Apbk20/OpenAirInterface_Notes/blob/main/Error-2.txt)

# 5. Attempt to fix error
## 5.1 only one slice 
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
### 5.1.1 Build FlexRIC
```
cd ~/flexric && mkdir build && cd build && cmake .. && make -j8
sudo make install
ctest
```
By default the service model libraries will be installed in the path /usr/local/lib/flexric while the configuration file in /usr/local/etc/flexric.

### 5.1.2 change FlexRIC.conf IP address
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
### 5.1.3 ERROR UE on before xApp
```
[NR_MAC]   Frame.Slot 256.0
UE RNTI bce1 CU-UE-ID 1 in-sync PH 36 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE bce1: CQI 14, RI 1, PMI (0,3)
UE bce1: UL-RI 2, TPMI 0
UE bce1: dlsch_rounds 349/1/1/0, dlsch_errors 0, pucch0_DTX 1, BLER 0.00000 MCS (1) 9
UE bce1: ulsch_rounds 277/223/9/5, ulsch_errors 4, ulsch_DTX 5, BLER 0.73184 MCS (1) 6
UE bce1: MAC:    TX         217249 RX          57712 bytes
UE bce1: LCID 1: TX            810 RX            915 bytes
UE bce1: LCID 2: TX              0 RX              0 bytes
UE bce1: LCID 4: TX         132615 RX          24656 bytes

LLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   [E2-Agent]: RC CONTROL rx, RIC Style Type 2, Action ID 6
[NR_MAC]   Add default DL slice id 99, label default, sst 0, sd 0, slice sched algo NVS_CAPACITY, pct_reserved 0.05, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   configure slice 0, label SST1SD1, Dedicated_PRB_Policy_Ratio 70
[NR_MAC]   add DL slice id 1, label SST1SD1, slice sched algo NVS_CAPACITY, pct_reserved 0.66, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   Failed matching UE rnti bce1 with current slice (sst 1, sd 1), might lost user plane data
[E2-AGENT]: CONTROL ACKNOWLEDGE tx
[NR_MAC]   Frame.Slot 384.0
UE RNTI bce1 CU-UE-ID 1 in-sync PH 29 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE bce1: CQI 14, RI 1, PMI (0,3)
UE bce1: UL-RI 2, TPMI 0
UE bce1: dlsch_rounds 361/1/1/0, dlsch_errors 0, pucch0_DTX 1, BLER 0.00000 MCS (1) 9
UE bce1: ulsch_rounds 291/233/9/5, ulsch_errors 4, ulsch_DTX 5, BLER 0.74228 MCS (1) 6
UE bce1: MAC:    TX         219853 RX          61560 bytes
UE bce1: LCID 1: TX            813 RX            937 bytes
UE bce1: LCID 2: TX              0 RX              0 bytes
UE bce1: LCID 4: TX         132615 RX          24656 bytes

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   UE bce1: reported RSRP index 8 invalid
[NR_MAC]   UE bce1: reported RSRP index 8 invalid
[NR_MAC]   Invalid timing advance offset for RNTI bce1
[NR_MAC]   UE bce1: reported RSRP index 8 invalid
[NR_MAC]   Invalid timing advance offset for RNTI bce1
[NR_MAC]   Invalid timing advance offset for RNTI bce1
[NR_PHY]   [RAPROC] 477.19 Initiating RA procedure with preamble 30, energy 51.0 dB (I0 81, thres 120), delay 6 start symbol 4 freq index 0
[NR_MAC]   477.19 UE RA-RNTI 010f TC-RNTI edf3: Activating RA process index 0
[NR_MAC]   UE edf3: 478.7 Generating RA-Msg2 DCI, RA RNTI 0x10f, state 1, CoreSetType 0, RAPID 30
[NR_MAC]   UE edf3: Msg3 scheduled at 478.17 (478.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0xedf3
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0xedf3 received correctly, adding UE MAC Context RNTI 0xedf3
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Setting NSSAI sst: 0, sd: 0 for SRB: 1
[NR_MAC]   Matched slice, Add UE rnti 0xedf3 to slice idx 0, sst 0, sd 0
[RLC]   Activated srb0 for UE 60915
[RLC]   Added srb 1 to UE 60915
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xedf3 (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0xedf3 (ignore this warning for RA)
[NR_RRC]   Decoding CCCH: RNTI edf3, payload_size 6
[NR_RRC]   Accept Reestablishment Request UE physCellId 0 cause Other Failure
[NR_MAC]   NR band duplex spacing is 0 KHz (nr_bandtable[35].band = 77)
[NR_RRC]   Reestablishment update key pci=0, earfcn_dl=663264
[NR_RRC]   [RAPROC] UE edf3 Logical Channel DL-DCCH, Generating NR_RRCReestablishment (bytes 2)
[NR_RRC]   Set PDCP security UE 1 RNTI edf3 nca 0 nia 2 in RRCReestablishment
[PDCP]   SRB 1 re-established
[PDCP]   SRB 2 re-established
[E1AP]   UE 1: updating PDU session ID 1 (1 bearers)
[PDCP]   DRB 1 re-established
[NR_MAC]   No CU UE ID stored for UE RNTI edf3, adding CU UE ID 1
[NR_MAC]   Remove NR rnti 0xbce1
[RLC]   Remove UE 60915
[RLC]   Update old UE ID 48353 context to ID 60915
[RRC]   UE 1: PDU session ID 1 modified 1 bearers
[NR_MAC]   UE edf3 Generate msg4: feedback at  479.17, payload 21 bytes, next state WAIT_Msg4_ACK
[NR_MAC]   handle_nr_uci_pucch_0_1(): unknown RNTI bce1 in PUCCH UCI
[NR_MAC]   no RA proc for RNTI 0xbce1 in Msg3/PUSCH
[NR_MAC]   (UE RNTI 0xedf3) Received Ack of RA-Msg4. CBRA procedure succeeded!
[NR_PHY]   [RAPROC] 493.19 Initiating RA procedure with preamble 55, energy 51.0 dB (I0 81, thres 120), delay 6 start symbol 0 freq index 0
[NR_MAC]   493.19 UE RA-RNTI 010b TC-RNTI 8ea9: Activating RA process index 0
[NR_MAC]   UE 8ea9: 494.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 55
[NR_MAC]   UE 8ea9: Msg3 scheduled at 494.17 (494.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0x8ea9
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0x8ea9 received correctly, adding UE MAC Context RNTI 0x8ea9
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xedf3 (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0x8ea9 (ignore this warning for RA)
[NR_MAC]   UE edf3: Could not find a HARQ process at  494.18!
[NR_MAC]   UE edf3 Generate msg4: feedback at  497. 8, payload 21 bytes, next state WAIT_Msg4_ACK
[NR_MAC]   (UE RNTI 0xedf3) Received Ack of RA-Msg4. CBRA procedure succeeded!
[NR_PHY]   [RAPROC] 501.19 Initiating RA procedure with preamble 23, energy 51.0 dB (I0 90, thres 120), delay 7 start symbol 0 freq index 0
[NR_MAC]   501.19 UE RA-RNTI 010b TC-RNTI 7146: Activating RA process index 0
[NR_MAC]   UE 7146: 502.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 23
[NR_MAC]   UE 7146: Msg3 scheduled at 502.17 (502.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0x7146
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0x7146 received correctly, adding UE MAC Context RNTI 0x7146
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0xedf3 (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0x7146 (ignore this warning for RA)
[RLC]   Remove UE 36521
[RLC]   Warning: ue 36521 not found
[NR_MAC]   Remove NR rnti 0x8ea9
[NR_MAC]   (509.3) RA Contention Resolution timer expired for UE 0xedf3, RA procedure failed...
[RLC]   Remove UE 60915
free(): invalid pointer
Aborted
```




### 5.1.4 Error UE on after xApp 
```
UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 896.0

[NR_MAC]   Frame.Slot 0.0

[NR_MAC]   [E2-Agent]: RC CONTROL rx, RIC Style Type 2, Action ID 6
[NR_MAC]   Add default DL slice id 99, label default, sst 0, sd 0, slice sched algo NVS_CAPACITY, pct_reserved 0.05, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   configure slice 0, label SST1SD1, Dedicated_PRB_Policy_Ratio 70
[NR_MAC]   add DL slice id 1, label SST1SD1, slice sched algo NVS_CAPACITY, pct_reserved 0.66, ue sched algo nr_proportional_fair_wbcqi_dl
[NR_MAC]   no UE connected
[E2-AGENT]: CONTROL ACKNOWLEDGE tx
[NR_MAC]   Frame.Slot 128.0

[NR_MAC]   Frame.Slot 256.0

[NR_MAC]   Frame.Slot 384.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLUULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 512.0

[NR_MAC]   Frame.Slot 640.0

[NR_MAC]   Frame.Slot 768.0

[NR_MAC]   Frame.Slot 896.0

[NR_MAC]   Frame.Slot 0.0

[NR_MAC]   Frame.Slot 128.0

[NR_MAC]   Frame.Slot 256.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLUULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLDL[HW]   [recv] received 42732 samples out of 61440
[HW]   Time: 23.8044 s
ERROR_CODE_OVERFLOW (Out of sequence error)

[PHY]   rx_rf: Asked for 61440 samples, got 42732 from USRP
[PHY]   problem receiving samples
LDL[HW]   [recv] received 0 samples out of 61440
[HW]   Time: 23.8044 s
ERROR_CODE_OVERFLOW (Out of sequence error)

[PHY]   rx_rf: Asked for 61440 samples, got 0 from USRP
[PHY]   problem receiving samples
LLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 384.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 512.0

[NR_MAC]   Frame.Slot 640.0

[NR_MAC]   Frame.Slot 768.0

[NR_MAC]   Frame.Slot 896.0

[NR_MAC]   Frame.Slot 0.0

[NR_MAC]   Frame.Slot 128.0

[NR_MAC]   Frame.Slot 256.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLUULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLUULLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 384.0

[NR_MAC]   Frame.Slot 512.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 640.0

[NR_MAC]   Frame.Slot 768.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 896.0

[NR_MAC]   Frame.Slot 0.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_MAC]   Frame.Slot 128.0

[NR_MAC]   Frame.Slot 256.0

UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLUULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_PHY]   [RAPROC] 375.19 Initiating RA procedure with preamble 44, energy 51.0 dB (I0 76, thres 120), delay 6 start symbol 0 freq index 0
[NR_MAC]   375.19 UE RA-RNTI 010b TC-RNTI 23b4: Activating RA process index 0
[NR_MAC]   UE 23b4: 376.7 Generating RA-Msg2 DCI, RA RNTI 0x10b, state 1, CoreSetType 0, RAPID 44
[NR_MAC]   UE 23b4: Msg3 scheduled at 376.17 (376.7 k2 7 TDA 3)
[NR_MAC]   Adding new UE context with RNTI 0x23b4
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0x23b4 received correctly, adding UE MAC Context RNTI 0x23b4
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Setting NSSAI sst: 0, sd: 0 for SRB: 1
[NR_MAC]   Matched slice, Add UE rnti 0x23b4 to slice idx 0, sst 0, sd 0
[RLC]   Activated srb0 for UE 9140
[RLC]   Added srb 1 to UE 9140
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0x23b4 (state WAIT_Msg3)
[NR_RRC]   Decoding CCCH: RNTI 23b4, payload_size 6
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0x23b4 (ignore this warning for RA)
[NR_RRC]   Created new UE context: CU UE ID 1 DU UE ID 9140 (rnti: 23b4, random ue id 902ecaa265000000)
[RRC]   activate SRB 1 of UE 1
[NR_RRC]   rrc_gNB_generate_RRCSetup for RNTI 23b4
[NR_MAC]   No CU UE ID stored for UE RNTI 23b4, adding CU UE ID 1
[NR_MAC]   UE 23b4 Generate msg4: feedback at  377. 7, payload 225 bytes, next state WAIT_Msg4_ACK
[NR_MAC]   (UE RNTI 0x23b4) Received Ack of RA-Msg4. CBRA procedure succeeded!
[NR_RRC]   UE 1 Processing NR_RRCSetupComplete from UE
[NGAP]   [gNB 0] Build NGAP_NAS_FIRST_REQ adding in s_TMSI: GUAMI amf_set_id 0 amf_region_id 1 ue 23b4
[NR_RRC]   [FRAME 00000][gNB][MOD 00][RNTI 1] UE State = NR_RRC_CONNECTED 
[NGAP]   UE 1: Chose AMF ''P)j�' (assoc_id 55) through selected PLMN Identity index 0 MCC 1 MNC 1
[NR_MAC]   Frame.Slot 384.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 37 dB PCMAX 21 dBm, average RSRP 0 (0 meas)
UE 23b4: dlsch_rounds 2/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.10000 MCS (0) 9
UE 23b4: ulsch_rounds 4/0/0/0, ulsch_errors 0, ulsch_DTX 0, BLER 0.10000 MCS (0) 9
UE 23b4: MAC:    TX            123 RX            102 bytes
UE 23b4: LCID 1: TX             62 RX             45 bytes

[NR_MAC]   UE 23b4: reported RSRP index 0 invalid
[NGAP]   NGAP_FIND_PROTOCOLIE_BY_ID ie is NULL (searching for ie: 110)
[NGAP]   could not find NGAP_ProtocolIE_ID_id_UEAggregateMaximumBitRate
[NGAP]   Initial Context Request, GUAMI mcc 1 mnc 1 mnc_len 2
[NGAP]   NGAP_FIND_PROTOCOLIE_BY_ID ie is NULL (searching for ie: 71)
[NGAP]   AllowedNSSAI.list.count 3
[NGAP]   Initial Context Request, allowed_nssai ST 1 SD 0xffffff
[NGAP]   Initial Context Request, allowed_nssai ST 1 SD 0xffffff
[NGAP]   Initial Context Request, allowed_nssai ST 1 SD 0xffffff
[NR_RRC]   [gNB 0][UE 1] Selected security algorithms (0x7faa0800514c): ciphering 0, integrity 2 (algorithms changed)
[NR_RRC]   [gNB 0][UE 23b4] Saved security key FF71B92911A28701339443ECDD38E55AD3457CC9A796EA4541A789743A1F5B3E
[NR_RRC]   UE 1 Logical Channel DL-DCCH, Generate SecurityModeCommand (bytes 3)
[NR_MAC]   Number of DRBs = 0 and SRBs = 0
UULLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL[NR_RRC]   [FRAME 00000][gNB][MOD 00][RNTI 1] received securityModeComplete on UL-DCCH 1 from UE
[NR_MAC]   NR band duplex spacing is 0 KHz (nr_bandtable[35].band = 77)
[NR_RRC]   UE 1: Generate RRCReconfiguration (bytes 271, xid 2)
[NR_RRC]   UE 1: Receive RRC Reconfiguration Complete message (xid 2)
[NR_RRC]   Send message to sctp: NGAP_InitialContextSetupResponse
[NR_RRC]   UE 1: Logical Channel DL-DCCH, Generate NR UECapabilityEnquiry (bytes 8, xid 3)
[NR_RRC]   UE 1: received UE capabilities (xid 3)
[NR_RRC]   Send message to ngap: NGAP_UE_CAPABILITIES_IND
[NR_MAC]   Frame.Slot 512.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 38 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE 23b4: CQI 15, RI 1, PMI (0,3)
UE 23b4: dlsch_rounds 26/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.02824 MCS (0) 9
UE 23b4: ulsch_rounds 35/4/0/0, ulsch_errors 0, ulsch_DTX 4, BLER 0.11402 MCS (0) 8
UE 23b4: MAC:    TX           3203 RX           2124 bytes
UE 23b4: LCID 1: TX            697 RX            849 bytes

[NR_MAC]   Frame.Slot 640.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 34 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE 23b4: CQI 15, RI 1, PMI (0,3)
UE 23b4: dlsch_rounds 38/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.00798 MCS (0) 9
UE 23b4: ulsch_rounds 50/6/0/0, ulsch_errors 0, ulsch_DTX 6, BLER 0.12869 MCS (0) 6
UE 23b4: MAC:    TX           4600 RX           3096 bytes
UE 23b4: LCID 1: TX            700 RX            879 bytes

[NR_MAC]   Frame.Slot 768.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 35 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE 23b4: CQI 15, RI 1, PMI (0,3)
UE 23b4: dlsch_rounds 53/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.00203 MCS (0) 9
UE 23b4: ulsch_rounds 69/6/0/0, ulsch_errors 0, ulsch_DTX 6, BLER 0.03271 MCS (0) 7
UE 23b4: MAC:    TX           6287 RX           4192 bytes
UE 23b4: LCID 1: TX            706 RX            939 bytes

[NR_MAC]   Frame.Slot 896.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 35 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE 23b4: CQI 15, RI 1, PMI (0,3)
UE 23b4: dlsch_rounds 67/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.00052 MCS (0) 9
UE 23b4: ulsch_rounds 83/6/0/0, ulsch_errors 0, ulsch_DTX 6, BLER 0.00924 MCS (0) 7
UE 23b4: MAC:    TX           7851 RX           5286 bytes
UE 23b4: LCID 1: TX            709 RX            965 bytes

[NR_MAC]   Frame.Slot 0.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 30 dB PCMAX 21 dBm, average RSRP -72 (16 meas)
UE 23b4: CQI 15, RI 1, PMI (0,3)
UE 23b4: dlsch_rounds 81/0/0/0, dlsch_errors 0, pucch0_DTX 0, BLER 0.00013 MCS (0) 9
UE 23b4: ulsch_rounds 98/6/0/0, ulsch_errors 0, ulsch_DTX 6, BLER 0.00235 MCS (0) 7
UE 23b4: MAC:    TX           9415 RX           6468 bytes
UE 23b4: LCID 1: TX            712 RX            991 bytes

[NGAP]   PDUSESSIONSetup initiating message
[NGAP]   Handle Pdusession Setup Request, nssai ST 1 SD 0xffffff
[NR_RRC]   [gNB 0] gNB_ue_ngap_id 1 
[NR_RRC]   Adding pdusession 1, total nb of sessions 1
[NR_RRC]   UE 1: configure DRB ID 1 for PDU session ID 1
[RRC]   selecting CU-UP ID 3584 based on exact NSSAI match (1:0xffffff)
[RRC]   UE 1 associating to CU-UP assoc_id -1 out of 1 CU-UPs
[GTPU]   [100] Created tunnel for UE ID 1, teid for incoming: 6132a19b, teid for outgoing 2 to remote IPv4: 192.168.71.134, IPv6 ::
[PDCP]   added drb 1 to UE ID 1
[SDAP]   Default DRB for the created SDAP entity: 1 
[RRC]   activate SRB 2 of UE 1
[RLC]   Added srb 2 to UE 9140
[RLC]   Added drb 1 to UE 9140
[RLC]   Added DRB to UE 9140
[NR_MAC]   UE 23b4: received capabilities, updating CellGroupConfig
[NR_RRC]   SRS configured with 2 ports
[NR_MAC]   Number of DRBs = 1 and SRBs = 1
[NR_MAC]   number of QOS flows mapped to DRB_id 1: 1
[NR_MAC]   Setting NSSAI sst: 0, sd: 0 for SRB: 2
[NR_MAC]   Setting NSSAI sst: 1, sd: 16777215 for DRB: 1
[E1AP]   UE 1: updating PDU session ID 1 (1 bearers)
[RRC]   UE 23b4 replacing existing CellGroupConfig with new one received from DU
[NR_RRC]   UE 1: Generate RRCReconfiguration (bytes 331, xid 0)
[RRC]   UE 1: PDU session ID 1 modified 1 bearers
[NR_MAC]   UE 23b4: reported RSRP index 5 invalid
[NR_MAC]   UE 23b4: reported RSRP index 5 invalid
[NR_MAC]   UE 23b4: reported RSRP index 5 invalid
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[NR_MAC]   Frame.Slot 128.0
UE RNTI 23b4 CU-UE-ID 1 in-sync PH 26 dB PCMAX 21 dBm, average RSRP -73 (15 meas)
UE 23b4: CQI 14, RI 1, PMI (0,3)
UE 23b4: UL-RI 2, TPMI 0
UE 23b4: dlsch_rounds 104/19/19/14, dlsch_errors 14, pucch0_DTX 65, BLER 0.52794 MCS (1) 1
UE 23b4: ulsch_rounds 111/14/8/8, ulsch_errors 8, ulsch_DTX 38, BLER 0.52244 MCS (1) 6
UE 23b4: MAC:    TX          16168 RX           6857 bytes
UE 23b4: LCID 1: TX           6139 RX           1086 bytes
UE 23b4: LCID 2: TX              0 RX              0 bytes
UE 23b4: LCID 4: TX              0 RX              0 bytes

[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[NR_MAC]   UE 23b4: reported RSRP index 0 invalid
[NR_MAC]   UE 23b4: reported RSRP index 0 invalid
[NR_MAC]   Invalid timing advance offset for RNTI 23b4
[RLC]   max RETX reached on SRB 1
[NR_MAC]   UE 23b4: reported RSRP index 0 invalid
[NR_MAC]   Invalid timing advance offset for RNTI 23b4
[RLC]   max RETX reached on SRB 1
[RLC]   max RETX reached on SRB 1
[NR_MAC]   Invalid timing advance offset for RNTI 23b4
[RLC]   max RETX reached on SRB 1
[NR_PHY]   [RAPROC] 159.19 Initiating RA procedure with preamble 34, energy 51.0 dB (I0 80, thres 120), delay 6 start symbol 4 freq index 0
[NR_MAC]   159.19 UE RA-RNTI 010f TC-RNTI 33d2: Activating RA process index 0
[NR_MAC]   UE 33d2: 160.7 Generating RA-Msg2 DCI, RA RNTI 0x10f, state 1, CoreSetType 0, RAPID 34
[NR_MAC]   UE 33d2: Msg3 scheduled at 160.17 (160.7 k2 7 TDA 3)
[NR_MAC]   Invalid timing advance offset for RNTI 23b4
[NR_MAC]   Adding new UE context with RNTI 0x33d2
[NR_MAC]   [gNB 0][RAPROC] PUSCH with TC_RNTI 0x33d2 received correctly, adding UE MAC Context RNTI 0x33d2
[NR_MAC]   [RAPROC] RA-Msg3 received (sdu_lenP 7)
[NR_MAC]   Setting NSSAI sst: 0, sd: 0 for SRB: 1
[NR_MAC]   Matched slice, Add UE rnti 0x33d2 to slice idx 0, sst 0, sd 0
[RLC]   Activated srb0 for UE 13266
[RLC]   Added srb 1 to UE 13266
[NR_MAC]   Activating scheduling RA-Msg4 for TC_RNTI 0x33d2 (state WAIT_Msg3)
[NR_MAC]   Unexpected ULSCH HARQ PID 0 (have -1) for RNTI 0x33d2 (ignore this warning for RA)
[NR_RRC]   Decoding CCCH: RNTI 33d2, payload_size 6
[NR_RRC]   Accept Reestablishment Request UE physCellId 0 cause Other Failure
[NR_MAC]   NR band duplex spacing is 0 KHz (nr_bandtable[35].band = 77)
[NR_RRC]   Reestablishment update key pci=0, earfcn_dl=663264
[NR_RRC]   [RAPROC] UE 33d2 Logical Channel DL-DCCH, Generating NR_RRCReestablishment (bytes 2)
[NR_RRC]   Set PDCP security UE 1 RNTI 33d2 nca 0 nia 2 in RRCReestablishment
[PDCP]   SRB 1 re-established
[PDCP]   SRB 2 re-established
[E1AP]   UE 1: updating PDU session ID 1 (1 bearers)
[PDCP]   DRB 1 re-established
[NR_MAC]   No CU UE ID stored for UE RNTI 33d2, adding CU UE ID 1
free(): invalid pointer
Aborted
```

## 5.2 Add SD = 1 to UE in database 
navigate to 
```
code  ~/MAC_slicing_oai_MR/doc/tutorial_resources/oai-cn5g/database/oai_db.sql
```

change SD to 1 in line 213 - 221 
```
INSERT INTO `SessionManagementSubscriptionData` (`ueid`, `servingPlmnid`, `singleNssai`, `dnnConfigurations`) VALUES
('001010000000001', '00101', '{\"sst\": 1, \"sd\": \"1\"}','{\"oai\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 6,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"},\"staticIpAddress\":[{\"ipv4Addr\": \"12.1.1.101\"}]},\"ims\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4V6\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 2,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"}}}');
INSERT INTO `SessionManagementSubscriptionData` (`ueid`, `servingPlmnid`, `singleNssai`, `dnnConfigurations`) VALUES
('001010000000002', '00101', '{\"sst\": 1, \"sd\": \"1\"}','{\"oai\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 6,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"},\"staticIpAddress\":[{\"ipv4Addr\": \"12.1.1.102\"}]},\"ims\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4V6\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 2,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"}}}');
INSERT INTO `SessionManagementSubscriptionData` (`ueid`, `servingPlmnid`, `singleNssai`, `dnnConfigurations`) VALUES
('001010000000003', '00101', '{\"sst\": 1, \"sd\": \"1\"}','{\"oai\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 6,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"},\"staticIpAddress\":[{\"ipv4Addr\": \"12.1.1.103\"}]},\"ims\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4V6\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 2,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"}}}');
INSERT INTO `SessionManagementSubscriptionData` (`ueid`, `servingPlmnid`, `singleNssai`, `dnnConfigurations`) VALUES
('001010000000004', '00101', '{\"sst\": 1, \"sd\": \"1\"}','{\"oai\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 6,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"},\"staticIpAddress\":[{\"ipv4Addr\": \"12.1.1.104\"}]},\"ims\":{\"pduSessionTypes\":{ \"defaultSessionType\": \"IPV4V6\"},\"sscModes\": {\"defaultSscMode\": \"SSC_MODE_1\"},\"5gQosProfile\": {\"5qi\": 2,\"arp\":{\"priorityLevel\": 15,\"preemptCap\": \"NOT_PREEMPT\",\"preemptVuln\":\"PREEMPTABLE\"},\"priorityLevel\":1},\"sessionAmbr\":{\"uplink\":\"1000Mbps\", \"downlink\":\"1000Mbps\"}}}');
```

### Error 5.2.1 


### Fix to error
Line 13 in gnb conf 
from 
```
plmn_list = ({ mcc = 001; mnc = 01; mnc_length = 2; snssaiList = ({ sst = 1; }); });
```
to 
```
plmn_list = ({ mcc = 001; mnc = 01; mnc_length = 2; snssaiList = ({ sst = 1, sd = 0x000001; }); });
```
