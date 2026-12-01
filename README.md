> **Canonical source:** https://git.communitycoins.org/Rings-Of-Trust/Ring-Of-Trust-service  
> Mirrors (GitLab/GitHub) may be read-only and may lag behind.

# ROT Server

This repository provides the reference implementation of a ROT
(Ring of Trust) service for CommunityCoins.

A ROT service connects to a local full-node Core wallet and maintains the
indexed blockchain state required by lightweight CommunityCoins wallets.
The current implementation is written in PHP (`rot.php`) and can run directly
or as part of a Docker Compose installation.

ROT is not a custodial service. Wallet seeds, private keys and transaction
signing remain inside the user's browser.

## Architecture

The operational Ring of Trust consists of four cooperating layers:

1. **Wallet** – derives addresses, constructs and signs transactions locally.
2. **Proxy** – provides the public HTTPS endpoint used by browser wallets.
3. **ROT service** – supplies indexed coin state and transaction services.
4. **Core wallet** – provides access to the coin's blockchain and peer network.

The normal request path is:

```text
Browser wallet → HTTPS proxy → ROT service → Core wallet---
```

## Further Reading

Three articles further motivate design choices for the ROT implementation:

- [Why We Choose Legacy](https://medium.com/@support_4739/why-we-choose-legacy-3376b8f9415c)  
- [Rethinking SPV](https://medium.com/@support_4739/rethinking-spv-toward-a-stateless-peer-verified-backend-layer-for-blockchain-light-clients-7fd5e2906601)  
- [Enhanced Stateless, Poll-Optimized Light Client Network Architecture: A Technical Analysis](https://medium.com/@support_4739/title-enhanced-stateless-poll-optimized-light-client-network-architecture-a-technical-analysis-9f54243e71f5)  

---

## Contributing

Contributions are welcome!  

This project is still early stage, so even small contributions make a big difference:  
- Testing and reporting bugs.  
- Sharing feedback on the [design considerations](/Spv-infra/rot/docs/considerations.md).  
- Improving documentation.  
- Suggesting or discussing features.  

Don't hesitate — your perspective helps shape ROT into a robust, decentralized SPV layer.  
See the [Issue Board](/Spv-infra/rot/boards) for an overview of tasks and progress.  
You can also browse the full [Issues list](/Spv-infra/rot/issues).

## Requirements

- PHP 7.4 - 8.3 CLI (with `shmop` enabled)  
- Linux environment (tested on Ubuntu / Docker)  
- Access to a local blockchain core (tested on egulden(EFL), auroracoin(AUR), canadaecoin(CDN), deutche emark(DEM) and cryptoescudo(CESC))  

---

## ▶️ Usage

Run the server:

```
#!/usr/bin/env bashbash
php rot.php --config="/var/<ecoincore>/rot/<coin>/rot.conf" 
```


If no php is available we would advice installing/using docker and create a virtual php-image as such:

***Dockerfile:***

```Dockerfile
FROM php:8.3-cli

RUN docker-php-ext-install shmop
```
***bash / script:***
```bash
docker build -t cc-php-rot:8.3 .
```

and use it as such

***bash / script:***
```
#!/usr/bin/env bash
[ -z "$1" ] \&\& { echo "Usage: $0 <coin>"; exit 2; }

docker rm -f "rot-$1" >/dev/null 2>\&1 || true

ECOINCORE="/var/data/communitycoins"

COIN="$1"

docker run -d \\
 --name "rot-$COIN" \\
 --network host \\
 --log-driver=none \\
-v "$ECOINCORE:$ECOINCORE" \\
cc-php-rot:8.3 php \\
 -d memory\_limit=2G \\
 -d log\_errors=1 \\
 -d error\_reporting=E\_ALL \\
 -d display\_errors=1 \\
 -d error\_log="/var/data/communitycoins/rot/rot\_$COIN.log" \\
$ECOINCORE/rot/rot.php --config="$ECOINCORE/$COIN/rot/rot.conf"
```

If you run multiple core-wallets you might have this directory-structures
```text
communitycoins/
├── rot/
│   ├── Dockerfile
│   ├── rot.php
│   └── rot.sh
├── aur/
│   ├── blockchain/
│   └── rot/
│       └── rot.conf
├── boli/
│   ├── blockchain/
│   └── rot/
│       └── rot.conf
├── cdn/
├── cesc/
├── dem/
├── efl/
├── fjc/
├── pak/
├── rubtc/
├── slg/
├── efl/
```
With these commands you have ease control over the ROT infrastructure:
```bash
# Show running spv-servers and their status
docker ps -a --filter name='rot-' --format 'table {{.Names}}\t{{.Status}}'

# start a single server
./rot.sh efl

# stop a single server
docker stop rot-efl
```
