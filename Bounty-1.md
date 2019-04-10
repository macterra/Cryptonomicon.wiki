# Test bounties with BTCPay Server

## Metadata

| key | value |
| --- | ----- |
| issue/discussion | [#1](https://github.com/macterra/Cryptonomicon/issues/1) |
| [Gatekeeper](https://cryptotechguru.github.io/Cryptonomicon/Roles/Gatekeeper) | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Keymaster](https://cryptotechguru.github.io/Cryptonomicon/Roles/Keymaster)   | [@macterra](https://macterra.github.io/macterra-space/) |
| [Treasurer](https://cryptotechguru.github.io/Cryptonomicon/Roles/Treasurer)   | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Project](https://cryptotechguru.github.io/Cryptonomicon/Projects/)    | [Cryptonomicon](https://cryptotechguru.github.io/Cryptonomicon/) |

## Requirements (Gatekeeper)

1. Fork the [Equibit](https://github.com/Equibit) blockchain source code so we can continue development independently.

## Estimate (Keymaster)

| size | hours (P50/P90) | bounty (BTC) |
| ---- | --------------- | ------------ |
| L    | 20/40           | 0.5          |

There are three major components included:
1. core node software
1. block miner
1. block explorer

The [equibit-core](https://github.com/Equibit/equibit-core) repo is standalone, but there is an associated [docker](https://github.com/Equibit/equibit-core-docker) repo for building the node container and a windows binaries repo that is the target of continuous builds that will also have to be updated.

The [bfgminer](https://github.com/Equibit/bfgminer-eqb) repo depends on a customized [libblkmaker](https://github.com/Equibit/libblkmaker).

We will also fork the [block explorer](https://github.com/Equibit/explorer) though it is not yet functional. It may be a good base for future development.

Estimate will include getting a continuous build of the core repo working on [Travis-CI](https://travis-ci.org/) and testing the following builds manually:
* core windows binaries (Visual Studio build)
* core windows binaries (Travis build)
* core docker container
* core build from source on Ubuntu
* miner windows binaries (mingw cross-compile)
* miner build from source on Ubuntu

## Bounty (Treasurer)

* Address: (private)
* Currency Network: BTC
* Status: Full

## Deliverables (Keymaster)

* [OCEAN](https://github.com/project-ocean) github organization
  * [core node repo](https://github.com/project-ocean/equibit-core)
  * [bgminer repo](https://github.com/project-ocean/bfgminer-sha3)
  * [libblkmaker repo](https://github.com/project-ocean/libblkmaker-sha3)
  * [block explorer repo](https://github.com/project-ocean/explorer)
  * [docker repo](https://github.com/project-ocean/equibit-core-docker)
* [node docker image](https://cloud.docker.com/u/macterra/repository/docker/macterra/ocean-core)
* [Travis build](https://travis-ci.org/) [![Build Status](https://travis-ci.org/project-ocean/equibit-core.svg?branch=dev)](https://travis-ci.org/project-ocean/equibit-core)
  * [windows binaries repo](https://github.com/project-ocean/windows-binaries/tree/master/node/0.2.1) archives Travis mingw builds