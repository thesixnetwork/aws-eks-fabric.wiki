SSH to bastion EC2, then exe to cli pod

```bash
kubectl exec -it cli-5b655f584d-2nbf8 --namespace org0 /bin/bash
```

then execute

```bash
cd /opt/gopath/src
go get github.com/hyperledger/fabric-chaincode-go/shim
go get github.com/hyperledger/fabric-protos-go/peer
git clone https://github.com/thesixnetwork/sacc.git
```

then start deploy

```bash
export CHANNELNAME=mychannel;
export CHAINCODENAME=sample_cc;
export CHAINCODEVERSION=1.0.1.5;
                        
export ORG=org1         
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052
export CORE_PEER_ID=peer2-${ORG}
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051
export CORE_PEER_LOCALMSPID=${ORG}MSP
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp

peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -p sacc
                    
export ORG=org2
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052
export CORE_PEER_ID=peer2-${ORG}
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051
export CORE_PEER_LOCALMSPID=${ORG}MSP
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp

peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -p sacc

export ORG=org1
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key                                                                 
export CORE_PEER_TLS_ENABLED=true                                                                                                     
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true                                                                                          
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem                                                                    
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem                                                                          
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052                                                                                  
export CORE_PEER_ID=peer2-${ORG}                                                                                                      
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051                                                                                     
export CORE_PEER_LOCALMSPID=${ORG}MSP                                                                                                 
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp                                                                            
export ORDERER_CONN_ARGS="-o orderer3-org0.org0:7050 --cafile /data/org0-ca-chain.pem"                                                
result=$(peer chaincode list -C mychannel --instantiated | grep $CHAINCODENAME)                                                       
if [ -n "$result" ]; then                                                                                                             
  peer chaincode upgrade -n $CHAINCODENAME -v $CHAINCODEVERSION -c '{"Args":["init","1"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS -P "OR ('org0MSP.member', 'org1MSP.member', 'org2MSP.member')"
else                                                                                                                                  
  peer chaincode instantiate -n $CHAINCODENAME -v $CHAINCODEVERSION -c '{"Args":["init","1"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS -P "OR ('org0MSP.member', 'org1MSP.member', 'org2MSP.member')"
fi                                                                                                                                    
                                                                                                                                                                                                                          
echo "Test Invoking"                                                                                                                                                                                                      
                                                                                                                                                                                                                          
export ORDERER_CONN_ARGS="-o orderer3-org0.org0:7050 --cafile /data/org1-ca-chain.pem"
peer chaincode invoke -n $CHAINCODENAME -c '{"Args":["set", "a", "30"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS
peer chaincode query -n $CHAINCODENAME -c '{"Args":["query","a"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS

```

# Another example 

```bash
kubectl exec -it cli-5b655f584d-2nbf8 --namespace org0 /bin/bash
```

then execute

```bash
cd /opt/gopath/src
go get github.com/hyperledger/fabric-chaincode-go/shim
go get github.com/hyperledger/fabric-protos-go/peer
git clone https://github.com/thesixnetwork/six-echo-chaincode.git
```

then start deploy

```bash
export CHANNELNAME=mychannel;
export CHAINCODENAME=echo_asset;
export CHAINCODEVERSION=1.7;
                        
export ORG=org1         
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052
export CORE_PEER_ID=peer2-${ORG}
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051
export CORE_PEER_LOCALMSPID=${ORG}MSP
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp

peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -p six-echo-chaincode
                    
export ORG=org2
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052
export CORE_PEER_ID=peer2-${ORG}
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051
export CORE_PEER_LOCALMSPID=${ORG}MSP
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp

peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -p six-echo-chaincode

export ORG=org1
export CORE_PEER_TLS_CLIENTCERT_FILE=/data/tls/peer2-${ORG}-client.crt
export CORE_PEER_TLS_CLIENTKEY_FILE=/data/tls/peer2-${ORG}-client.key                                                                 
export CORE_PEER_TLS_ENABLED=true                                                                                                     
export CORE_PEER_TLS_CLIENTAUTHREQUIRED=true                                                                                          
export CORE_PEER_TLS_CLIENTROOTCAS_FILES=/data/${ORG}-ca-chain.pem                                                                    
export CORE_PEER_TLS_ROOTCERT_FILE=/data/${ORG}-ca-chain.pem                                                                          
export CORE_PEER_CHAINCODELISTENADDRESS=0.0.0.0:7052                                                                                  
export CORE_PEER_ID=peer2-${ORG}                                                                                                      
export CORE_PEER_ADDRESS=peer2-${ORG}.${ORG}:7051                                                                                     
export CORE_PEER_LOCALMSPID=${ORG}MSP                                                                                                 
export CORE_PEER_MSPCONFIGPATH=/data/orgs/${ORG}/admin/msp                                                                            
export ORDERER_CONN_ARGS="-o orderer3-org0.org0:7050 --cafile /data/org0-ca-chain.pem"                                                
result=$(peer chaincode list -C mychannel --instantiated | grep $CHAINCODENAME)                                                       
if [ -n "$result" ]; then                                                                                                             
  peer chaincode upgrade -n $CHAINCODENAME -v $CHAINCODEVERSION -c '{"Args":["init","1"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS -P "OR ('org0MSP.member', 'org1MSP.member', 'org2MSP.member')"
else                                                                                                                                  
  peer chaincode instantiate -n $CHAINCODENAME -v $CHAINCODEVERSION -c '{"Args":["init","1"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS -P "OR ('org0MSP.member', 'org1MSP.member', 'org2MSP.member')"
fi                                                                                                                                    
                                                                                                                                                                                                                          
echo "Test Invoking"                                                                                                                                                                                                      
                                                                                                                                                                                                                          
export ORDERER_CONN_ARGS="-o orderer3-org0.org0:7050 --cafile /data/org1-ca-chain.pem"
peer chaincode invoke -n $CHAINCODENAME -c '{"Args":["set", "a", "30"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS
peer chaincode query -n $CHAINCODENAME -c '{"Args":["query","a"]}' -C $CHANNELNAME $ORDERER_CONN_ARGS

```

New

```bash
export CHANNELNAME=mychannel;
export CHAINCODENAME=echo_asset;
export CHAINCODEVERSION=1.0
export ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer0.example.com/msp/tlscacerts/tlsca.example.com-cert.pem
export PEER0_ORG1_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
export PEER0_ORG2_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
export PEER0_ORG3_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org3.example.com/peers/peer0.org3.example.com/tls/ca.crt
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode
peer chaincode instantiate -o orderer0.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n $CHAINCODENAME -l golang -v 1.0 -c '{"Args":["init","1"]}' -P "OR ('Org0MSP.member', 'Org1MSP.member','Org2MSP.member')"
peer chaincode invoke -o orderer0.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n echo_asset --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles $PEER0_ORG1_CA --peerAddresses peer0.org2.example.com:7051 --tlsRootCertFiles $PEER0_ORG2_CA -c '{"Args":["create", "echo", "{\"digest\": \"052082404,704885186,717855455,421797376,349816055,802166650,635339137,293238346,949751037,315707217,533118608,415067840,732065950,508393732,986303037,839323631,096905201,804190117,242061206,846585429,889283673,624099008,775600422,043956748,032828457,282608653,926221118,986601950,253701734,226678548,692164240,848864426,349301268,323487459,718820919,405333046,074551536,178107609,643428881,208047681,248995346,595143977,671851893,291401265,012810272,400498272,953368553,115433213,030553261,534488642,357476323,053543885,301562059,115971129,856177450,011016720,447079644,243154307,078462811,984282624,226545584,670885286,959353659,427805484,796904985,323752167,974340431,590113209,536990474,487920767,087455496,917153155,206104025,054896458,464022707,363384803,418807476,203909907,038338607,779250571,501970224,102400169,357937902,158480746,852303910,332898688,939062921,764146664,634286943,783705569,008629179,708813657,526771220,860103080,674716091,911597337,761356081,247136216,627045955,462488428,387312037,256166421,289355726,782250345,996971346,568734867,940022998,236813090,132386174,550775996,479931676,825878162,267578745,051166304,014711229,690191528,246735926,236931507,548612179,786732611,508185315,713106376,933288124,428992034,838650935,495979701,383501184,133270259\", \"sha256\": \"9b70b1f92e68b680095ff9e5c7ff6ed678d99206b3a76cee2b366535bb6e090d\", \"size_file\": 7986, \"type\": \"TEXT\"}", "{\"print_time\": 1}", "{\"title\": \"Hyperledger - After check hit activity always see.\", \"image_url\": \"https://raw.githubusercontent.com/ianare/exif-samples/master/jpg/Canon_40D.jpg\", \"tags\": [\"watcharapon\"]}", "{\"isbn\": \"Cody Singleton\", \"author\": \"Amber Ford\", \"publisher\": \"Christine Long\", \"published_date\": 1574142753, \"language\": \"th\", \"number_of_pages\": \"100\"}", "{\"creator\": \"\", \"ref_creator\": \"\", \"owner\": \"\", \"ref_owner\": \"\"}"]}'
```