# Testnet cube_47-5

[xpla@v0.1.0](https://github.com/xpladev/xpla/releases/tag/v0.1.0) should be used to run the testnet.

- The genesis event for cube_47-5 testnet will occur **2022-08-30T10:00:00Z**

## Prerequisites
* Go v1.18+ or higher
* Git
* curl
* jq

## How to Setup

```shell
$ git clone https://github.com/xpladev/xpla
$ git checkout v0.1.0
$ make install

$ xplad init [moniker] --chain-id cube_47-5
$ wget https://raw.githubusercontent.com/xpladev/testnets/main/cube_47-5/genesis.json
$ cp genesis.json ~/.xpla/config/genesis.json

$ xplad start
```

### Known Peers
```
a3c55cd0c3d054900702a50e88a0b6abbc9c6013@67.213.124.134:26656
fdd6a1c61cc5b84a9c914e520f0e3f31a1505b23@34.64.250.213:26656
cf8c6a464bf5bc92744d6c74e0298114955856b8@34.64.165.123:26656
371649770dfb8612fe24d0881f798bc79dbf2697@43.166.32.254:26656
c84e210ee0e993476883047448b88354b99a9abc@43.166.25.248:26656
```
