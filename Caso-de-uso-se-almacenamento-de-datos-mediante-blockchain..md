## Obxectivo
Para este proxecto plantearemos un sistema mediante smart contracts que almacenará os datos rexistrados por un dispositivo. Isto permitirá garantizar a integridade dos datos almacenandoos en IPFS e gardando o seu hash na blockchain Ethereum grazas o smart contract.  
## Funcionamento do sistema
O sistema funcionara seguindo o seguinte fluxo:  
> 1. Recollida de datos. O nodo IoT recollera os valores de temperatura e CO2 e os procesará  
> 2. Almacenamento de datos. Xeraremos un arquivo cos datos e se subiran a IPFS, obrendo así un CID  
> 3. Rexistro. Mediante o noso Smart Contract almacenaremos o hash do CID   
## Implementación
Para a implementación deste exercicio volveremos usar node-red onde instanciaremos catro fluxos. O primeiro deles almacenará nun .txt os datos que vaiamos recolectando. No segundo fluxo subirenmos este ficheiro a Pinata, idealmente podemos subir este ficheiro cada día para ter un rexistro de datos por día. O terceiro serviranos para obter o ficheiro dende Pinata e comprobar que foi subido correctamente e e accesibel. O ultimo fluxo e o que se encarga de almacenar o hash mediante o smart contract na rede Ethereum.  
Con todo isto conseguímos finalmente un sistema que almacena os datos recollidos polo noso nodo de forma diaria gracias a bolckchain. 