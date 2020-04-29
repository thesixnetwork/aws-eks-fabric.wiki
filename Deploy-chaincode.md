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
cd /opt/gopath/src
go get github.com/hyperledger/fabric-chaincode-go/shim
go get github.com/hyperledger/fabric-protos-go/peer
go get github.com/satori/go.uuid
git clone https://github.com/thesixnetwork/six-echo-chaincode.git
export CHANNELNAME=mychannel;
export CHAINCODENAME=echo_asset;
export CHAINCODEVERSION=1.0
export ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer0.example.com/msp/tlscacerts/tlsca.example.com-cert.pem
export PEER0_ORG1_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
export PEER0_ORG2_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
export PEER0_ORG3_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org3.example.com/peers/peer0.org3.example.com/tls/ca.crt

CORE_PEER_LOCALMSPID="Org1MSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="Org1MSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ADDRESS=peer1.org1.example.com:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="Org2MSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG2_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ADDRESS=peer0.org2.example.com:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="Org2MSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG2_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
CORE_PEER_ADDRESS=peer1.org2.example.com:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="Org1MSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
CORE_PEER_ADDRESS=peer0.org1.example.com:7051
peer chaincode instantiate -o orderer0.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n $CHAINCODENAME -l golang -v 1.0 -c '{"Args":["init","1"]}' -P "OR ('Org0MSP.member', 'Org1MSP.member','Org2MSP.member')"


peer chaincode invoke -o orderer0.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n echo_asset --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles $PEER0_ORG1_CA -c '{"Args":["create", "echo", "{\"digest\": \"737561822,281351780,127509044,009058877,323868317,341892460,449501993,372211318,897377204,152696184,889728675,402907116,369638554,374636679,106857338,171847174,164317962,077355413,097105797,097611923,823688581,562658972,838885760,119342979,753948289,479778731,152959646,607973479,017643184,352469082,538001417,870793595,993525948,092921616,937107635,279272768,078484574,990135603,383578877,117147756,389680451,183777850,924138744,049141708,890908187,792052692,873803866,624189012,446734679,776168939,721750048,093001467,620953239,463582496,768090856,454859001,148124619,209569549,454608635,612190846,980184990,902241898,697733599,882919074,736296795,837135642,703757918,408293518,626979069,991780370,727870982,825607335,384009039,943211530,157944315,439242272,467591733,560572445,486547434,828399429,216632572,935376177,751007368,631849503,297357533,376960845,893632674,951944112,489459475,846345851,272113698,112402771,370922926,834509297,180682765,325822632,178193028,026491321,486224641,939308595,332677931,797480266,766569877,418241104,254168128,052985927,653604837,492954360,450610211,521960804,142430237,093641768,733055721,364758545,004259574,119624924,248793545,393317389,648746468,430384241,483500229,146105884,425719755,617703601,420203272,724239368,051414319,348080747\", \"sha256\": \"9b70b1f92e68b680095ff9e5c7ff6ed678d99206b3a76cee2b366535bb6e090d\", \"size_file\": 7986, \"type\": \"TEXT\"}", "{\"print_time\": 1}", "{\"title\": \"Hyperledger - After check hit activity always see.\", \"image_url\": \"https://raw.githubusercontent.com/ianare/exif-samples/master/jpg/Canon_40D.jpg\", \"tags\": [\"watcharapon\"]}", "{\"isbn\": \"Cody Singleton\", \"author\": \"Amber Ford\", \"publisher\": \"Christine Long\", \"published_date\": 1574142753, \"language\": \"th\", \"number_of_pages\": \"100\"}", "{\"creator\": \"\", \"ref_creator\": \"\", \"owner\": \"\", \"ref_owner\": \"\"}"]}'
```

Prod

```bash
cd /opt/gopath/src
go get github.com/hyperledger/fabric-chaincode-go/shim
go get github.com/hyperledger/fabric-protos-go/peer
go get github.com/satori/go.uuid
git clone https://github.com/thesixnetwork/six-echo-chaincode.git
export CHANNELNAME=sixchannel;
export CHAINCODENAME=echo_asset;
export CHAINCODEVERSION=1.0
export ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/echo.work/orderers/orderer0.echo.work/msp/tlscacerts/tlsca.echo.work-cert.pem
export PEER0_ORG1_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/echo.work/peers/peer0.echo.work/tls/ca.crt
export PEER0_ORG2_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/snap.echo.work/peers/peer0.snap.echo.work/tls/ca.crt

CORE_PEER_LOCALMSPID="EchoMSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/echo.work/users/Admin@echo.work/msp
CORE_PEER_ADDRESS=peer0.echo.work:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="EchoMSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/echo.work/users/Admin@echo.work/msp
CORE_PEER_ADDRESS=peer1.org1.example.com:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="SnapMSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG2_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/snap.echo.work/users/Admin@snap.echo.work/msp
CORE_PEER_ADDRESS=peer0.snap.echo.work:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="SnapMSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG2_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/snap.echo.work/users/Admin@snap.echo.work/msp
CORE_PEER_ADDRESS=peer1.snap.echo.work:7051
peer chaincode install -n $CHAINCODENAME -v $CHAINCODEVERSION -l golang -p six-echo-chaincode

CORE_PEER_LOCALMSPID="EchoMSP"
CORE_PEER_TLS_ROOTCERT_FILE=$PEER0_ORG1_CA
CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/echo.work/users/Admin@echo.work/msp
CORE_PEER_ADDRESS=peer0.echo.work:7051
peer chaincode instantiate -o orderer0.echo.work:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n $CHAINCODENAME -l golang -v 1.0 -c '{"Args":["init","1"]}' -P "OR ('OrdererMSP.member', 'EchoMSP.member','SnapMSP.member')"


peer chaincode invoke -o orderer0.example.com:7050 --tls true --cafile $ORDERER_CA -C $CHANNELNAME -n echo_asset --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles $PEER0_ORG1_CA -c '{"Args":["create", "echo", "{\"digest\": \"737561822,281351780,127509044,009058877,323868317,341892460,449501993,372211318,897377204,152696184,889728675,402907116,369638554,374636679,106857338,171847174,164317962,077355413,097105797,097611923,823688581,562658972,838885760,119342979,753948289,479778731,152959646,607973479,017643184,352469082,538001417,870793595,993525948,092921616,937107635,279272768,078484574,990135603,383578877,117147756,389680451,183777850,924138744,049141708,890908187,792052692,873803866,624189012,446734679,776168939,721750048,093001467,620953239,463582496,768090856,454859001,148124619,209569549,454608635,612190846,980184990,902241898,697733599,882919074,736296795,837135642,703757918,408293518,626979069,991780370,727870982,825607335,384009039,943211530,157944315,439242272,467591733,560572445,486547434,828399429,216632572,935376177,751007368,631849503,297357533,376960845,893632674,951944112,489459475,846345851,272113698,112402771,370922926,834509297,180682765,325822632,178193028,026491321,486224641,939308595,332677931,797480266,766569877,418241104,254168128,052985927,653604837,492954360,450610211,521960804,142430237,093641768,733055721,364758545,004259574,119624924,248793545,393317389,648746468,430384241,483500229,146105884,425719755,617703601,420203272,724239368,051414319,348080747\", \"sha256\": \"9b70b1f92e68b680095ff9e5c7ff6ed678d99206b3a76cee2b366535bb6e090d\", \"size_file\": 7986, \"type\": \"TEXT\"}", "{\"print_time\": 1}", "{\"title\": \"Hyperledger - After check hit activity always see.\", \"image_url\": \"https://raw.githubusercontent.com/ianare/exif-samples/master/jpg/Canon_40D.jpg\", \"tags\": [\"watcharapon\"]}", "{\"isbn\": \"Cody Singleton\", \"author\": \"Amber Ford\", \"publisher\": \"Christine Long\", \"published_date\": 1574142753, \"language\": \"th\", \"number_of_pages\": \"100\"}", "{\"creator\": \"\", \"ref_creator\": \"\", \"owner\": \"\", \"ref_owner\": \"\"}"]}'
```