# 1 Install 
## 1.1 Install prerequisites
```
git clone https://github.com/swig/swig.git
cd swig
git checkout release-4.1 
./autogen.sh
./configure --prefix=/usr/
make -j8
make install
``` 

## 1.2 Download the required dependencies.
Below an example of how to install it in ubuntu

```
sudo apt install libsctp-dev python3.8 cmake-curses-gui libpcre2-dev python-dev

```

# 2. Deployment
## 2.1 OAI RAN

### 2.1.1 Clone the OAI repository
```
git clone https://gitlab.eurecom.fr/oai/openairinterface5g ~/MR_5GNR_SLicing/oai
cd ~/MR_5GNR_SLicing/oai
```

## 2.1.2 update e2-agent

add the following file to ~/MR_5GNR_SLicing/oai

[update-e2-agent.patch](https://gitlab.eurecom.fr/-/project/223/uploads/bdd961a0ff5162bc75c0aa6d9558e712/update-e2-agent.patch)

```
git am update-e2-agent.patch
```
### 2.1.3 Build OAI with E2 Agent

By default, OAI will build the E2 Agent with E2AP v2 and KPM v2. If you want a different version, edit the variable E2AP_VERSION and KPM_VERSION at OAI's CMakeLists.txt file.

```
cd ~/MR_5GNR_SLicing/oai/cmake_targets/
./build_oai -I -w USRP --gNB --build-e2 --ninja -C

```

## 2.2 FlexRIC

By default, FlexRIC will build the nearRT-RIC with E2AP v2 and KPM v2. If you want a different version, edit the variable E2AP_VERSION and KPM_VERSION at FlexRIC's CMakeLists.txt file. Note that OAI's and FlexRIC's E2AP_VERSION and KPM_VERSION need to match due to O-RAN incompatibilities among versions.


### 2.2.1 Clone the FlexRIC repository
```
git clone https://gitlab.eurecom.fr/mosaic5g/flexric flexric
cd flexric/
```
### 2.2.2 update e2-agent

add the following file to ~/MR_5GNR_SLicing/oai

[update-e2-agent.patch](https://gitlab.eurecom.fr/-/project/223/uploads/bdd961a0ff5162bc75c0aa6d9558e712/update-e2-agent.patch)

```
git am update-e2-agent.patch
```

### 2.2.3 Build FlexRIC
```
mkdir build && cd build && cmake .. && make -j8
```
### 2.2.4 Installation of Service Models (SMs)
```
sudo make install
```
By default the service model libraries will be installed in the path /usr/local/lib/flexric while the configuration file in /usr/local/etc/flexric.


In order to configure E2 agent, please, add the following block in OAI's configuration file:
```
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/"
}
```
And change the IP of AMF and set USRP to X30xx



