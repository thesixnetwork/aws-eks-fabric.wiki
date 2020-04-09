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
export ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem
export PEER0_ORG1_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
export PEER0_ORG2_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
export PEER0_ORG3_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org3.example.com/peers/peer0.org3.example.com/tls/ca.crt
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode
peer chaincode instantiate -o orderer.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNEL_NAME -n $CHAINCODENAME -l golang -v 1.0 -c '{"Args":["init","1"]}' -P "OR ('Org0MSP.member', 'Org1MSP.member','Org2MSP.member')"
```