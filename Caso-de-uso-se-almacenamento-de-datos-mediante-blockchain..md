## Obxectivos
Para este proxecto plantearemos un sistema mediante smart contracts que almacenará os datos rexistrados por un dispositivo. Isto permitirá garantizar a integridade dos datos almacenandoos en IPFS e gardando o seu hash na blockchain Ethereum grazas o smart contract.  
## Funcionamento do sistema
O sistema funcionara seguindo o seguinte fluxo:
     1. Recollida de datos. O nodo IoT recollera os valores de temperatura e CO2 e os procesará
     2. Almacenamento de datos. Xeraremos un arquivo cos datos e se subiran a IPFS, obrendo así un CID
     3. Rexistro. Mediante o noso Smart Contract almacenaremos o hash do CID 
