
```
host: 'open-api.openocean.finance'
swagger: '2.0'
basePath: /
info:
  title: OpenOcean-Api
  description: OpenOcean Swagger API Spec
  version: 2.0.0
schemes:
  - https
tags:
  - name: Swap
    description: ''
  - name: Wallet
    description: ''
  - name: Cross
    description: ''
  - name: LimitOrder
    description: ''
  - name: Nft
    description: ''
paths:
  /cross_chain/v1/cross/quoteByOO:
    get:
      tags:
        - Cross
      summary: 'cross route '
      description: 'query demo '
      operationId: controller-cross-quoteByOO
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: query
          type: number
          name: fromChainId
          required: true
          description: 'eg:56 source chain '
          example: '56'
        - in: query
          type: number
          name: toChainId
          required: true
          description: 'eg:137 dst chain '
          example: '137'
        - in: query
          type: string
          name: fromSymbol
          required: true
          description: 'eg:USDT source chain token symbol '
          example: USDT
        - in: query
          type: string
          name: toSymbol
          required: true
          description: 'eg:USDT dst chain token symbol '
          example: USDT
        - in: query
          type: string
          name: amount
          required: true
          description: 'eg: 100000000 with decimals, 100 decimals is 6, amount 100000000 '
          example: ''
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /cross_chain/v1/cross/getCrossTransaction:
    get:
      tags:
        - Cross
      summary: 'get cross transaction '
      description: 'query demo '
      operationId: controller-cross-getCrossTransaction
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: query
          type: string
          name: account
          required: true
          description: 'user address '
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /cross_chain/v1/cross/getCrossStatus:
    get:
      tags:
        - Cross
      summary: 'get cross status '
      description: 'query demo '
      operationId: controller-cross-getCrossStatus
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: query
          type: number
          name: chainId
          required: true
          description: 'eg:56 chainId '
          example: '56'
        - in: query
          type: string
          name: hash
          required: true
          description: >-
            eg:0xb6a66f9676ed430407bc8b96063c8aab5ca663c45ec5d63047ade44061475e4a 
          example: '0xb6a66f9676ed430407bc8b96063c8aab5ca663c45ec5d63047ade44061475e4a'
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /cross_chain/v1/cross/getMinSend:
    get:
      tags:
        - Cross
      summary: 'get min send '
      description: 'query demo '
      operationId: controller-cross-minSend
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: query
          type: number
          name: fromChainId
          required: true
          description: 'source_chain '
        - in: query
          type: number
          name: toChainId
          required: true
          description: 'dst_chain '
        - in: query
          type: string
          name: address
          required: true
          description: 'eg: 0x55d398326f99059ff775485246999027b3197955 token address '
          example: ''
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v1/{chainId}/limit-order/address/{address}:
    get:
      tags:
        - LimitOrder
      summary: 'list by address '
      description: 'get limit order by address '
      operationId: controller-limitOrder-create
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chainId
          required: true
          description: 'eg: 1 chain id '
          example: ''
        - in: path
          type: string
          name: address
          required: true
          description: 'eg:0x000... user''s wallet address '
          example: 0x000...
        - in: query
          type: string
          name: statuses
          required: false
          description: 'eg:[1,3,4] order status code 1-unfill, 3-cancel, '
          example: '[1,3,4]'
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v1/{chainId}/limit-order/all:
    get:
      tags:
        - LimitOrder
      summary: 'list all '
      description: 'get all limit order '
      operationId: controller-limitOrder-update
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chainId
          required: true
          description: 'eg: 1 chain id '
          example: ''
        - in: query
          type: string
          name: statuses
          required: false
          description: 'eg:[1,3,4] order status code 1-unfill, 3-cancel, '
          example: '[1,3,4]'
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /nft/v2/{chain}/rankings:
    get:
      tags:
        - Nft
      summary: 'Rankings '
      description: 'get collection ranking by chain '
      operationId: controller-nft-rankings
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: time
          required: false
          description: 'eg:1d,7d,30d,all time period '
          example: 1d,7d,30d,all
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:0 pagination index '
          example: '0'
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit(max 20) '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/rankingsResponse'
          description: ''
      deprecated: false
  /nft/v2/{chain}/orders:
    get:
      tags:
        - Nft
      summary: 'NFT Orders '
      description: 'get collection all nfts listing by collection address '
      operationId: controller-nft-orders
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: filters
          required: true
          description: 'orderFilter filter condition '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:MTAwMDAwMDAwMDAwMDAwMF8yNTQx pagination index(response next) '
          example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
        - in: query
          type: string
          name: sort
          required: false
          description: 'eg:floorAskPrice sort field '
          example: floorAskPrice
        - in: query
          type: string
          name: amount
          required: false
          description: >-
            eg:{"0x16f71d593bc6446a16ef84551cf8d76ff5973db1":3} sudoswap needs
            this field, the initialization interface is {}, and the later
            refresh needs to pass the value,key-poolId (the id of the pool,
            returned by the orders interface), amount-the number of selected nft
            (default is 0) 
          example: '{"0x16f71d593bc6446a16ef84551cf8d76ff5973db1":3}'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/ordersResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/detail:
    get:
      tags:
        - Nft
      summary: 'NFT Detail '
      description: 'get nft info and listings by nft '
      operationId: controller-nft-detail
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: address
          required: true
          description: '0x16f71d593bc6446a16ef84551cf8d76ff5973db1 collection address '
        - in: query
          type: string
          name: tokenId
          required: true
          description: 'eg:2 nft id '
          example: '2'
        - in: query
          type: string
          name: code
          required: false
          description: 'eg:MTAwMDAwMDAwMDAwMDAwMF8yNTQx response code '
          example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
        - in: query
          type: number
          name: amount
          required: false
          description: 'eg:1 only sudoswap needs '
          example: '1'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/detailResponse'
          description: ''
      deprecated: false
  /nft/v2/{chain}/collections:
    get:
      tags:
        - Nft
      summary: 'Collections '
      description: 'get collections by filters '
      operationId: controller-nft-getDeltaAndCurveType
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: filters
          required: true
          description: 'collectionFilter filter condition '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:MTAwMDAwMDAwMDAwMDAwMF8yNTQx pagination index(response next) '
          example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
        - in: query
          type: string
          name: sort
          required: false
          description: 'eg:allTimeVolume sort field '
          example: allTimeVolume
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/collectionsResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/order/state:
    post:
      tags:
        - Nft
      summary: 'Order Status '
      description: 'check order status '
      operationId: controller-nft-importAsset
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/checkOrderRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/checkOrderResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/buy:
    post:
      tags:
        - Nft
      summary: 'Buy '
      description: 'get buy transaction '
      operationId: controller-nft-collections
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/buyRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/buyResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/sell:
    post:
      tags:
        - Nft
      summary: 'Create Listing '
      description: 'get sell signature data '
      operationId: controller-nft-assets
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/sellRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/sellResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/offer:
    post:
      tags:
        - Nft
      summary: 'Create Offer '
      description: 'get offer signature data '
      operationId: controller-nft-checkOrder
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/offerRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/sellResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/sign:
    post:
      tags:
        - Nft
      summary: 'Submit Order '
      description: 'post signature data to market '
      operationId: controller-nft-buy
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/signRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/signResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/quote:
    post:
      tags:
        - Nft
      summary: 'Quote Token '
      description: 'get Quote outAmount data '
      operationId: controller-nft-sell
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            type: array
          name: body
          required: true
          description: 'swapItem '
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/quoteResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/swap:
    post:
      tags:
        - Nft
      summary: 'Swap Token '
      description: 'get swap outAmount data '
      operationId: controller-nft-offer
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/swapRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/swapResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/cancel:
    post:
      tags:
        - Nft
      summary: 'Cancel '
      description: 'cancel listing and offer '
      operationId: controller-nft-sign
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: body
          schema:
            $ref: '#/definitions/cancelRequest'
          name: body
          required: true
          description: ''
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/cancelResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/nfts:
    get:
      tags:
        - Nft
      summary: 'NFTs '
      description: 'get all nfts '
      operationId: controller-nft-report
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: address
          required: true
          description: 'wallet address '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:1 pagination index(response next) '
          example: '1'
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/nftsResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/offers:
    get:
      tags:
        - Nft
      summary: 'Offers '
      description: 'get all offers '
      operationId: controller-nft-testscan
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: address
          required: true
          description: 'wallet address '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:1 pagination index(response next) '
          example: '1'
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/offersResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/listings:
    get:
      tags:
        - Nft
      summary: 'Listings '
      description: 'get all listings '
      operationId: controller-nft-getOrders
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: address
          required: true
          description: 'wallet address '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:1 pagination index(response next) '
          example: '1'
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/listingsResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/address/activity:
    get:
      tags:
        - Nft
      summary: 'User Activity '
      description: 'get all activity by wallet address '
      operationId: controller-nft-quote
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: address
          required: true
          description: 'wallet address '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:MTAwMDAwMDAwMDAwMDAwMF8yNTQx pagination index(response next) '
          example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/activityByAddressResponse'
          description: ''
      deprecated: false
  /nft/v1/{chain}/collection/activity:
    get:
      tags:
        - Nft
      summary: 'Collection Activity '
      description: 'get all activity by collection or nft '
      operationId: controller-nft-swap
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg:eth,avax,polygon,arbitrum,optimism,solana chain code '
          example: eth,avax,polygon,arbitrum,optimism,solana
        - in: query
          type: string
          name: collection
          required: true
          description: 'ranking response id(address or slug) '
        - in: query
          type: string
          name: collectionSlug
          required: false
          description: 'collection slug '
        - in: query
          type: string
          name: tokenId
          required: false
          description: 'nft id '
        - in: query
          type: string
          name: offset
          required: false
          description: 'eg:MTAwMDAwMDAwMDAwMDAwMF8yNTQx pagination index(response next) '
          example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
        - in: query
          type: string
          name: limit
          required: false
          description: 'eg:20 pagination limit '
          example: '20'
      security: []
      responses:
        '200':
          schema:
            $ref: '#/definitions/activityByCollectionResponse'
          description: ''
      deprecated: false
  /v3/{chain}/quote:
    get:
      tags:
        - Swap
      summary: 'quote '
      description: 'query demo '
      operationId: controller-swap-quote
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: >-
            eg:bsc support chains:
            https://docs.openocean.finance/dev/supported-chains 
          example: bsc
        - in: query
          type: string
          name: inTokenAddress
          required: true
          description: >-
            eg:0x55d398326f99059ff775485246999027b3197955 you want to sell token
            address 
          example: '0x55d398326f99059ff775485246999027b3197955'
        - in: query
          type: string
          name: outTokenAddress
          required: true
          description: >-
            eg:0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d you want to buy token
            address 
          example: '0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d'
        - in: query
          type: string
          name: amount
          required: true
          description: 'eg: 1 token amount without decimals '
          example: ''
        - in: query
          type: string
          name: slippage
          required: true
          description: 'eg: 1 1% means 1, max 50 '
          example: ''
        - in: query
          type: string
          name: gasPrice
          required: true
          description: 'eg: 5 without decimals '
          example: ''
        - in: query
          type: string
          name: enabledDexIds
          required: false
          description: 'ID of dexes that can be accessed through dexList endpoint'
        - in: query
          type: string
          name: disabledDexIds
          required: false
          description: 'ID of dexes that can be accessed through dexList endpoint'
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v3/{chain}/swap_quote:
    get:
      tags:
        - Swap
      summary: 'swap_quote '
      description: 'get swap data '
      operationId: controller-swap-swap_quote
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: >-
            eg:bsc support chains:
            https://docs.openocean.finance/dev/supported-chains 
          example: bsc
        - in: query
          type: string
          name: inTokenAddress
          required: true
          description: >-
            eg:0x55d398326f99059ff775485246999027b3197955 you want to sell token
            address 
          example: '0x55d398326f99059ff775485246999027b3197955'
        - in: query
          type: string
          name: outTokenAddress
          required: true
          description: >-
            eg:0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d you want to buy token
            address 
          example: '0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d'
        - in: query
          type: string
          name: amount
          required: true
          description: 'eg: 1 token amount without decimals '
          example: ''
        - in: query
          type: string
          name: slippage
          required: true
          description: 'eg: 1 1% means 1, max 50 '
          example: ''
        - in: query
          type: string
          name: gasPrice
          required: true
          description: 'eg: 5 without decimals '
          example: ''
        - in: query
          type: string
          name: account
          required: true
          description: 'eg: 0x000... user''s wallet address '
          example: ''
        - in: query
          type: string
          name: sender
          required: false
          description: >- 
            The caller address. 
            Token Delivery Logic
            If a sender address is specified,   the sender address will be set as sender(caller), and account address will be set as receiver.

            If no sender address is specified, the account address will automatically be set as the sender(caller) and receiver.'
        - in: query
          type: string
          name: enabledDexIds
          required: false
          description: 'ID of dexes that can be accessed through dexList endpoint'
        - in: query
          type: string
          name: disabledDexIds
          required: false
          description: 'ID of dexes that can be accessed through dexList endpoint'
        - in: query
          type: string
          name: referrer
          required: false
          description: 'The wallet address used to be mark as partners and receive an extra referrerFee from user.'
        - in: query
          type: string
          name: referrerFee
          required: false
          description: 'Specify the percentage of in-token you wish to receive from the transaction, within the range of 0% to 3%, with 1% represented as ''1''.'
      security: []
      responses:
        '200':
          description: ''
      deprecated: false
  /v3/{chain}/getTransaction:
    get:
      tags:
        - Swap
      summary: 'getTransaction '
      description: 'get user''s transaction by hash '
      operationId: controller-swap-getTransaction
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: >-
            eg:bsc support chains:
            https://docs.openocean.finance/dev/supported-chains 
          example: bsc
        - in: query
          type: string
          name: hash
          required: true
          description: >-
            eg:
            0x4e32ab6e0e9ff2db6157a14b0d4bac018f1633e14b3cccbd56541f24f191a5b4
            hash 
          example: ''
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v3/{chain}/tokenList:
    get:
      tags:
        - Swap
      summary: 'tokenList '
      description: 'get chain token list '
      operationId: controller-swap-tokenList
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: >-
            eg:bsc support chains:
            https://docs.openocean.finance/dev/supported-chains 
          example: bsc
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v3/{chain}/dexList:
    get:
      tags:
        - Swap
      summary: 'dexList '
      description: 'get Dexes List '
      operationId: controller-swap-dexList
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: >-
            get Dexes List 
          example: bsc
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v3/{chain}/createWallet:
    get:
      tags:
        - Wallet
      summary: 'create wallet '
      description: 'create user''s wallet '
      operationId: controller-wallet-createWallet
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg: bsc chain code '
          example: ''
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
  /v3/{chain}/getBalance:
    get:
      tags:
        - Wallet
      summary: 'get balance '
      description: 'get balance by account '
      operationId: controller-wallet-getBalance
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: path
          type: string
          name: chain
          required: true
          description: 'eg: bsc chain code '
          example: ''
        - in: query
          type: string
          name: account
          required: true
          description: 'eg: 0x000... user''s wallet address '
          example: ''
        - in: query
          type: string
          name: inTokenAddress
          required: true
          description: 'eg: token address '
          example: ''
      security: []
      responses:
        default:
          description: successful operation
      deprecated: false
securityDefinitions: {}
definitions:
  checkOrder:
    type: object
    required:
      - market
      - tokenType
      - collection
      - tokenId
      - code
      - amount
      - expired
    properties:
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
          - sudoswap
      tokenType:
        type: string
        description: nft type
        example: ERC721
        enum:
          - ERC721
          - ERC1155
      collection:
        type: string
        description: nft collection
        example: '0x4E1f41613c9084FdB9E34E11fAE9412427480e56'
      tokenId:
        type: number
        description: nft id
        example: '3048'
      code:
        type: string
        description: orders reponse code
        example: ''
      amount:
        type: number
        description: buy quantity
        example: '1'
      expired:
        type: boolean
        description: is expired
        example: 'false'
  approveItem:
    type: object
    required:
      - from
      - to
      - data
      - value
    properties:
      from:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      to:
        type: string
        description: to address
        example: '0xEA0413a4deB46291f8074401465fc6eC7cd584a5'
      data:
        type: string
        description: transaction data
        example: 0x09ba153d0000000000000000000000000000...
      value:
        type: string
        description: value
        example: 0x
  buyTransactionData:
    type: object
    required:
      - from
      - to
      - data
      - value
    properties:
      from:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      to:
        type: string
        description: to address
        example: '0xEA0413a4deB46291f8074401465fc6eC7cd584a5'
      data:
        type: string
        description: transaction data
        example: 0x09ba153d0000000000000000000000000000...
      value:
        type: string
        description: value
        example: 0x
      approve:
        type: array
        require: true
        description: approve list
        items:
          $ref: '#/definitions/approveItem'
  floorPrice:
    type: object
    required:
      - symbol
      - icon
      - value
    properties:
      symbol:
        type: string
        description: token symbol
        example: ETH
      icon:
        type: string
        description: token icon
        example: >-
          https://cloudstorage.openocean.finance/images/1637894743832_8242841824007741.png
      value:
        type: number
        description: price
        example: '70.99'
  volume:
    type: object
    required:
      - 1day
      - 7day
      - 30day
      - allTime
    properties:
      1day:
        type: number
        description: 1day volume
        example: '3214.9985'
      7day:
        type: number
        description: 7day volume
        example: '43249.40795'
      30day:
        type: number
        description: 30day volume
        example: '74316.84229'
      allTime:
        type: number
        description: allTime volume
        example: '1062155.90567'
  rankings:
    type: object
    required:
      - id
      - slug
      - name
      - image
      - primaryContract
      - discordUrl
      - twitterUsername
      - description
      - tokenCount
      - onSaleCount
      - floorAskPrice
      - isVerified
    properties:
      id:
        type: string
        description: id
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      slug:
        type: string
        description: slug
        example: boredapeyachtclub
      name:
        type: string
        description: name
        example: Bored Ape Yacht Club
      image:
        type: string
        description: image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      primaryContract:
        type: string
        description: contract address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      discordUrl:
        type: string
        description: discord
        example: https://discord.gg/3P5K3dzgdB
      twitterUsername:
        type: string
        description: twitter
        example: BoredApeYC
      description:
        type: string
        description: description
        example: The Bored Ape Yacht Club is a collection of 10,000 unique...
      tokenCount:
        type: number
        description: nft count
        example: '10000'
      onSaleCount:
        type: number
        description: nft listing count
        example: '359'
      floorAskPrice:
        type: number
        description: floor price
        example: '70.99'
      floorPrice:
        description: floor price object
        $ref: '#/definitions/floorPrice'
      volume:
        description: volume
        $ref: '#/definitions/volume'
      volumeChange:
        description: volume
        $ref: '#/definitions/volume'
      isVerified:
        type: boolean
        description: is verified
        example: 'true'
  collection:
    type: object
    required:
      - id
      - slug
      - name
      - image
    properties:
      id:
        type: string
        description: id
        example: '0x6187e7a47cebf45b307bf70d109ce343f60d2366'
      slug:
        type: string
        description: slug
        example: boredapeyachtclub
      name:
        type: string
        description: name
        example: Bored Ape Yacht Club
      image:
        type: string
        description: image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
  orderPaymentAsset:
    type: object
    required:
      - symbol
      - address
      - image
      - decimals
    properties:
      symbol:
        type: string
        description: token symbol
        example: ETH
      address:
        type: string
        description: token address
        example: '0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE'
      image:
        type: string
        description: token icon
        example: >-
          https://cloudstorage.openocean.finance/images/1637894743832_8242841824007741.png
      decimals:
        type: number
        description: decimals
        example: '18'
  orders:
    type: object
    required:
      - id
      - contract_address
      - collection
      - token_id
      - name
      - schema_name
      - market
      - price
      - owner
      - status
      - image_url
      - traits
      - code
      - paymentAsset
      - isFlagged
    properties:
      id:
        type: string
        description: id
        example: '0x4bfbc9593399323db54622d11a1456087c5037cb421c803dd59d74db20c8ee0e'
      contract_address:
        type: string
        description: contract address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      collection:
        description: collection info
        $ref: '#/definitions/collection'
      token_id:
        type: number
        description: nft id
        example: '3048'
      name:
        type: string
        description: nft name
        example: 'RSTLSS x CrypToadz #7053'
      schema_name:
        type: string
        description: nft type
        example: erc721
      market:
        type: string
        description: market
        example: opensea
      price:
        type: number
        description: unit price
        example: '116000000000000000'
      owner:
        type: string
        description: nft owner
        example: '0x849213bb7f84bb720ede09ec8273f036f00ef4af'
      status:
        type: string
        description: status
        example: ''
      image_url:
        type: string
        description: nft image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      traits:
        type: array
        description: nft traites
        example: '[]'
        items:
          type: string
      code:
        type: string
        description: code
        example: eyJzb3VyY2UiOiJpbmRleGVyIiwib3JkZXJJZCI6IjB4NGJmYmM
      paymentAsset:
        description: pay token info
        $ref: '#/definitions/orderPaymentAsset'
      isFlagged:
        type: boolean
        description: is flagged
        example: 'true'
  traits:
    type: object
    required:
      - key
      - kind
      - value
      - tokenCount
      - onSaleCount
      - floorAskPrice
      - createdAt
    properties:
      key:
        type: string
        description: trait name
        example: Garment Artist
      kind:
        type: string
        description: value type
        example: string
      value:
        type: string
        description: value
        example: RSTLSS
      tokenCount:
        type: number
        description: nft count
        example: '1825'
      onSaleCount:
        type: number
        description: on sale count
        example: '215'
      floorAskPrice:
        type: number
        description: floor price
        example: '0.116'
      topBidValue:
        type: number
        description: ''
        example: null
      createdAt:
        type: string
        description: ''
        example: '2023-02-26T00:51:20.661Z'
  paymentAssetItem:
    type: object
    required:
      - id
      - symbol
      - isNative
    properties:
      id:
        type: string
        description: id
        example: UGF5bWVudEFzc2V0VHlwZTo2MzM=
      symbol:
        type: string
        description: ''
        example: ETH
      isNative:
        type: boolean
        description: is native
        example: 'true'
  owner:
    type: object
    required:
      - address
    properties:
      address:
        type: string
        description: owner address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
  detailOrder:
    type: object
    required:
      - market
      - price
      - priceUsd
      - end_at
      - amount
      - code
      - paymentAsset
    properties:
      market:
        type: string
        description: market
        example: opensea
      price:
        type: number
        description: unit price
        example: '0.116'
      priceUsd:
        type: number
        description: unit price(usd)
        example: '190.30759'
      end_at:
        type: number
        description: end time
        example: '1679794525000'
      amount:
        type: number
        description: order quantity
        example: '1'
      code:
        type: string
        description: code
        example: eyJzb3VyY2UiOiJpbmRleGVyIiwib3JkZXJJZCI6IjB4NGJmYmM
      paymentAsset:
        description: pay token info
        $ref: '#/definitions/orderPaymentAsset'
  detail:
    type: object
    required:
      - contract_address
      - collection
      - name
      - image_url
      - schema_name
      - symbol
      - description
      - token_traits
      - token_id
      - paymentAssets
      - isMakeOffer
      - owner
      - isFlagged
      - orders
    properties:
      contract_address:
        type: string
        description: contract address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      collection:
        description: collection info
        $ref: '#/definitions/collection'
      name:
        type: string
        description: nft name
        example: 'RSTLSS x CrypToadz #7053'
      image_url:
        type: string
        description: nft image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      schema_name:
        type: string
        description: nft type
        example: erc721
      symbol:
        type: string
        description: ''
        example: ''
      description:
        type: string
        description: description
        example: The Bored Ape Yacht Club is a collection of 10,000 unique...
      token_traits:
        type: array
        description: nft traits
        items:
          $ref: '#/definitions/traits'
      token_id:
        type: number
        description: nft id
        example: '3048'
      paymentAssets:
        type: array
        description: pay token info
        items:
          $ref: '#/definitions/paymentAssetItem'
      isMakeOffer:
        type: boolean
        description: is make offer
        example: 'true'
      owner:
        description: nft owner
        $ref: '#/definitions/owner'
      isFlagged:
        type: boolean
        description: is flagged
        example: 'true'
      orders:
        type: array
        description: order list
        items:
          $ref: '#/definitions/detailOrder'
  orderData:
    type: object
    required:
      - offerer
      - startTime
      - endTime
    properties:
      offerer:
        type: string
        description: offerer
        example: '0x36b35012F3728105ea3f49830ccdFBa615C1d8c9'
      startTime:
        type: string
        description: startTime
        example: '1678850216'
      endTime:
        type: string
        description: endTime
        example: '1679455016'
  makerOrder:
    type: object
    required:
      - orderData
      - clientMessage
    properties:
      orderData:
        description: order info
        $ref: '#/definitions/orderData'
      clientMessage:
        type: string
        description: wallet signature info
        example: >-
          {"types":{"EIP712Domain":[{"name":"name","type":"string"},{"name":"version","type":"string"},{"name":"chainId","type":"uint256"},{"name":"verifyingContract","type":"address"}],"OrderComponents":[{"name":"offerer","type":"address"},{"name":"zone","type":"address"},{"name":"offer","type":"OfferItem[]"},{"name":"consideration","type":"ConsiderationItem[]"},{"name":"orderType","type":"uint8"},{"name":"startTime","type":"uint256"},{"name":"endTime","type":"uint256"},{"name":"zoneHash","type":"bytes32"},{"name":"salt","type":"uint256"},{"name":"conduitKey","type":"bytes32"},{"name":"counter","type":"uint256"}],"OfferItem":[{"name":"itemType","type":"uint8"},{"name":"token","type":"address"},{"name":"identifierOrCriteria","type":"uint256"},{"name":"startAmount","type":"uint256"},{"name":"endAmount","type":"uint256"}],"ConsiderationItem":[{"name":"itemType","type":"uint8"},{"name":"token","type":"address"},{"name":"identifierOrCriteria","type":"uint256"},{"name":"startAmount","type":"uint256"},{"name":"endAmount","type":"uint256"},{"name":"recipient","type":"address"}]},"primaryType":"OrderComponents","domain":{"name":"Seaport","version":"1.4","chainId":"43114","verifyingContract":"0x00000000000001ad428e4906aE43D8F9852d0dD6"},"message":{"offerer":"0x36b35012F3728105ea3f49830ccdFBa615C1d8c9","offer":[{"itemType":1,"token":"0xB31f66AA3C1e785363F0875A1B74E27b85FD66c7","identifierOrCriteria":"0","startAmount":"100000000000000000","endAmount":"100000000000000000"}],"consideration":[{"itemType":5,"token":"0x511aee0146d766a9d93ceb389d231027da337aae","identifierOrCriteria":"34764134852202977902901412833944492149291647691505058355650743849890357553001","startAmount":1,"endAmount":1,"recipient":"0x36b35012F3728105ea3f49830ccdFBa615C1d8c9"},{"itemType":1,"token":"0xB31f66AA3C1e785363F0875A1B74E27b85FD66c7","identifierOrCriteria":"0","startAmount":"500000000000000","endAmount":"500000000000000","recipient":"0x0000a26b00c1F0DF003000390027140000fAa719"}],"startTime":"1678850216","endTime":"1679455016","orderType":0,"zone":"0x0000000000000000000000000000000000000000","zoneHash":"0x0000000000000000000000000000000000000000000000000000000000000000","salt":"3696241172858127690","conduitKey":"0x0000007b02230091a7ed01230072f7006a004d60a8d4e71d599b8104250f0000","totalOriginalConsiderationItems":2,"counter":"0"}}
  sellOrder:
    type: object
    required:
      - makerOrder
      - orderHash
    properties:
      makerOrder:
        description: order info
        $ref: '#/definitions/makerOrder'
      orderHash:
        type: string
        description: sdk signature hash
        example: '0xda105357dab470fb524e4c4c22ad9b00d21b5ae0fc38327bc92268f4c77df4bc'
      approve:
        description: nft approve data
        $ref: '#/definitions/approveItem'
  cancelTransactionData:
    type: object
    required:
      - from
      - to
      - data
      - value
    properties:
      from:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      to:
        type: string
        description: to address
        example: '0xEA0413a4deB46291f8074401465fc6eC7cd584a5'
      data:
        type: string
        description: transaction data
        example: 0x09ba153d0000000000000000000000000000...
      value:
        type: string
        description: value
        example: 0x
  nfts:
    type: object
    required:
      - contract_address
      - collection_slug
      - collection_name
      - name
      - token_id
      - tokenAmount
      - on_sale
      - schema_name
      - floorPrice
      - image_url
      - code
      - paymentAsset
    properties:
      contract_address:
        type: string
        description: collection address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      collection_slug:
        type: string
        description: collection slug
        example: boredapeyachtclub
      collection_name:
        type: string
        description: collection name
        example: RSTLSS x CrypToadz
      name:
        type: string
        description: nft name
        example: 'RSTLSS x CrypToadz #7053'
      token_id:
        type: number
        description: nft id
        example: '3048'
      tokenAmount:
        type: number
        description: nft count
        example: '1'
      on_sale:
        type: boolean
        description: is on sale
        example: 'true'
      schema_name:
        type: string
        description: nft type
        example: erc721
      floorPrice:
        type: number
        description: unit price(decimals)
        example: '116000000000000000'
      image_url:
        type: string
        description: nft owner
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      code:
        type: string
        description: code
        example: eyJzb3VyY2UiOiJpbmRleGVyIiwib3JkZXJJZCI6IjB4NGJmYmM
      paymentAsset:
        description: pay token info
        $ref: '#/definitions/orderPaymentAsset'
  offers:
    type: object
    required:
      - contract_address
      - collection_slug
      - collection_name
      - name
      - token_id
      - tokenAmount
      - amount
      - price
      - time
      - orderType
      - market
      - on_sale
      - isCollection
      - isExpired
      - schema_name
      - floorPrice
      - image_url
      - code
      - paymentAsset
    properties:
      contract_address:
        type: string
        description: collection address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      collection_slug:
        type: string
        description: collection slug
        example: boredapeyachtclub
      collection_name:
        type: string
        description: collection name
        example: RSTLSS x CrypToadz
      name:
        type: string
        description: nft name
        example: 'RSTLSS x CrypToadz #7053'
      token_id:
        type: number
        description: nft id
        example: '3048'
      tokenAmount:
        type: number
        description: nft count
        example: '1'
      amount:
        type: number
        description: offer amount
        example: '1'
      price:
        type: number
        description: unit price(decimals)
        example: '100000000000000'
      time:
        type: number
        description: end time
        example: '1669964657769'
      orderType:
        type: string
        description: order type
        example: offers
      market:
        type: string
        description: market
        example: opensea
      on_sale:
        type: boolean
        description: is on sale
        example: 'true'
      isCollection:
        type: boolean
        description: is collection offer
        example: 'true'
      isExpired:
        type: boolean
        description: is expired
        example: 'true'
      schema_name:
        type: string
        description: nft type
        example: erc721
      floorPrice:
        type: number
        description: floor price(decimals)
        example: '116000000000000000'
      image_url:
        type: string
        description: nft image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      code:
        type: string
        description: code
        example: eyJzb3VyY2UiOiJpbmRleGVyIiwib3JkZXJJZCI6IjB4NGJmYmM
      paymentAsset:
        description: pay token info
        $ref: '#/definitions/orderPaymentAsset'
  listings:
    type: object
    required:
      - contract_address
      - collection_slug
      - collection_name
      - name
      - token_id
      - tokenAmount
      - amount
      - price
      - time
      - orderType
      - market
      - on_sale
      - schema_name
      - floorPrice
      - image_url
      - code
      - paymentAsset
    properties:
      contract_address:
        type: string
        description: collection address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      collection_slug:
        type: string
        description: collection slug
        example: boredapeyachtclub
      collection_name:
        type: string
        description: collection name
        example: RSTLSS x CrypToadz
      name:
        type: string
        description: nft name
        example: 'RSTLSS x CrypToadz #7053'
      token_id:
        type: number
        description: nft id
        example: '3048'
      tokenAmount:
        type: number
        description: nft count
        example: '1'
      amount:
        type: number
        description: offer amount
        example: '1'
      price:
        type: number
        description: unit price(decimals)
        example: '100000000000000'
      time:
        type: number
        description: end time
        example: '1669964657769'
      orderType:
        type: string
        description: order type
        example: listings
      market:
        type: string
        description: market
        example: opensea
      on_sale:
        type: boolean
        description: is on sale
        example: 'true'
      schema_name:
        type: string
        description: nft type
        example: erc721
      floorPrice:
        type: number
        description: floor price(decimals)
        example: '116000000000000000'
      image_url:
        type: string
        description: nft image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      code:
        type: string
        description: code
        example: eyJzb3VyY2UiOiJpbmRleGVyIiwib3JkZXJJZCI6IjB4NGJmYmM
      paymentAsset:
        description: pay token info
        $ref: '#/definitions/orderPaymentAsset'
  marketItem:
    type: object
    required:
      - value
      - label
    properties:
      value:
        type: string
        description: market id
        example: opensea
      label:
        type: string
        description: market label
        example: OpenSea
  metadata:
    type: object
    required:
      - imageUrl
      - discordUrl
      - description
      - externalUrl
      - bannerImageUrl
      - twitterUsername
    properties:
      imageUrl:
        type: string
        description: nft image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      discordUrl:
        type: string
        description: discord
        example: https://discord.gg/3P5K3dzgdB
      description:
        type: string
        description: description
        example: The Bored Ape Yacht Club is a collection of 10,000 unique...
      externalUrl:
        type: string
        description: ''
        example: ''
      bannerImageUrl:
        type: string
        description: ''
        example: ''
      twitterUsername:
        type: string
        description: twitter
        example: BoredApeYC
  attributeValue:
    type: object
    required:
      - value
      - count
    properties:
      value:
        type: string
        description: value
        example: BATOWL
      count:
        type: number
        description: number of nft of this value
        example: '44'
  attribute:
    type: object
    required:
      - key
      - attributeCount
      - kind
    properties:
      key:
        type: string
        description: attribute key
        example: BACKGROUND
      attributeCount:
        type: number
        description: number of nft of this attribute
        example: '44'
      kind:
        type: number
        description: value type
        example: string
      values:
        type: array
        require: true
        description: value list
        items:
          $ref: '#/definitions/attributeValue'
  collections:
    type: object
    required:
      - id
      - slug
      - name
      - image
      - primaryContract
      - discordUrl
      - twitterUsername
      - description
      - tokenCount
      - onSaleCount
      - floorAskPrice
      - isVerified
      - offerMinPrice
      - isCollectionOffersEnabled
    properties:
      id:
        type: string
        description: id
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      slug:
        type: string
        description: slug
        example: boredapeyachtclub
      name:
        type: string
        description: name
        example: Bored Ape Yacht Club
      image:
        type: string
        description: image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
      primaryContract:
        type: string
        description: contract address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      discordUrl:
        type: string
        description: discord
        example: https://discord.gg/3P5K3dzgdB
      twitterUsername:
        type: string
        description: twitter
        example: BoredApeYC
      description:
        type: string
        description: description
        example: The Bored Ape Yacht Club is a collection of 10,000 unique...
      tokenCount:
        type: number
        description: nft count
        example: '10000'
      onSaleCount:
        type: number
        description: nft listing count
        example: '359'
      floorAskPrice:
        type: number
        description: floor price
        example: '70.99'
      floorPrice:
        description: floor price object
        $ref: '#/definitions/floorPrice'
      volume:
        description: volume
        $ref: '#/definitions/volume'
      volumeChange:
        description: volume
        $ref: '#/definitions/volume'
      isVerified:
        type: boolean
        description: is verified
        example: 'true'
      offerMinPrice:
        type: number
        description: min offer price
        example: '0.0145'
      isCollectionOffersEnabled:
        type: boolean
        description: is make collection offer
        example: 'true'
      marketplaceList:
        type: array
        require: true
        description: market list
        items:
          $ref: '#/definitions/marketItem'
      attributes:
        type: array
        require: true
        description: collection attributes
        items:
          $ref: '#/definitions/attribute'
  activityCollection:
    type: object
    required:
      - collectionSlug
      - collectionName
      - collectionImage
    properties:
      collectionSlug:
        type: string
        description: slug
        example: boredapeyachtclub
      collectionName:
        type: string
        description: name
        example: Bored Ape Yacht Club
      collectionImage:
        type: string
        description: image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
  activityToken:
    type: object
    required:
      - tokenAddress
      - tokenId
      - tokenName
      - tokenImage
    properties:
      tokenAddress:
        type: string
        description: contract address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      tokenId:
        type: number
        description: nft id
        example: '3048'
      tokenName:
        type: string
        description: name
        example: 'Bored Ape Yacht Club #3048'
      tokenImage:
        type: string
        description: image
        example: >-
          https://i.seadn.io/gae/Ju9CkWtV-1Okvf45wo8UctR-M9He2PjILP0oOvxE89AyiPPGtrR3gysu1Zgy0hjd2xKIgjJJtWIc0ybj4Vd7wv8t3pxDGHoJBzDB?w=500&auto=format
  activityByAddress:
    type: object
    required:
      - collection
      - token
      - type
      - amount
      - fromAddress
      - price
      - timestamp
    properties:
      collection:
        description: collection info
        $ref: '#/definitions/activityCollection'
      token:
        description: token info
        $ref: '#/definitions/activityToken'
      type:
        type: string
        description: activity type
        example: List
      amount:
        type: number
        description: nft count
        example: '1'
      fromAddress:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      toAddress:
        type: string
        description: to address
        example: '0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d'
      price:
        type: number
        description: unit price
        example: '0.0038'
      timestamp:
        type: number
        description: time
        example: '1676965006'
  swap:
    type: object
    required:
      - address
      - to
      - amount
      - outAmount
      - estimatedGas
    properties:
      address:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      to:
        type: string
        description: to address
        example: '0xEA0413a4deB46291f8074401465fc6eC7cd584a5'
      amount:
        type: number
        description: in amount
        example: 4986678460420321202...
      outAmount:
        type: number
        description: out amount
        example: '3616385441300520'
      estimatedGas:
        type: number
        description: estimatedGas
        example: '179198'
  quote:
    type: object
    required:
      - address
      - amount
      - outAmount
      - estimatedGas
    properties:
      address:
        type: string
        description: from address
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      amount:
        type: number
        description: in amount
        example: 4986678460420321202...
      outAmount:
        type: number
        description: out amount
        example: '3616385441300520'
      estimatedGas:
        type: number
        description: estimatedGas
        example: '179198'
  quoteByOORequest:
    type: object
    required:
      - fromSymbol
      - toSymbol
      - fromChainId
      - toChainId
      - amount
    properties:
      fromSymbol:
        type: string
        description: token symbol
      toSymbol:
        type: string
        description: token symbol
      fromChainId:
        type: number
        enum:
          - '1'
          - '56'
          - '137'
          - '43114'
          - '250'
          - '10'
          - '42161'
        description: chain id
      toChainId:
        type: number
        enum:
          - '1'
          - '56'
          - '137'
          - '43114'
          - '250'
          - '10'
          - '42161'
        description: chain id
      amount:
        type: string
        description: token amount
  minSendRequest:
    type: object
    required:
      - fromChainId
      - toChainId
      - address
    properties:
      fromChainId:
        type: number
        enum:
          - '1'
          - '56'
          - '137'
          - '43114'
          - '250'
          - '10'
          - '42161'
        description: chain id
      toChainId:
        type: number
        enum:
          - '1'
          - '56'
          - '137'
          - '43114'
          - '250'
          - '10'
          - '42161'
        description: chain id
      address:
        type: string
        description: token address
  crossStatusRequest:
    type: object
    required:
      - chainId
      - hash
    properties:
      chainId:
        type: number
        enum:
          - '1'
          - '56'
          - '137'
          - '43114'
          - '250'
          - '10'
          - '42161'
        description: chain id
      hash:
        type: string
        description: hash
  crossTransactionRequest:
    type: object
    required:
      - account
    properties:
      account:
        type: string
        description: token address
  collectionFilter:
    type: object
    required: []
    properties:
      address:
        type: string
        description: rankings reponse id(address or slug)
        example: '0x4Fabb145d64652a948d72533023f6E7A623C7C53'
      text:
        type: string
        description: search text
        example: boredapeyachtclub
  orderFilter:
    type: object
    required:
      - address
    properties:
      address:
        type: string
        description: rankings reponse id(address or slug)
        example: '0x4Fabb145d64652a948d72533023f6E7A623C7C53'
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
          - sudoswap
      searchAttributes:
        type: string
        description: attributes map
        example: '{"a":"x","b":"y"}'
  swapItem:
    type: object
    required:
      - address
      - to
      - amount
    properties:
      address:
        type: string
        description: from token
        example: '0x4Fabb145d64652a948d72533023f6E7A623C7C53'
      to:
        type: string
        description: to token
        example: '0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE'
      amount:
        type: number
        description: amount(decimals)
        example: '10000000'
  buyItem:
    type: object
    required:
      - market
      - tokenType
      - collection
      - tokenId
      - code
      - amount
      - price
    properties:
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
          - sudoswap
      tokenType:
        type: string
        description: nft type
        example: ERC721
        enum:
          - ERC721
          - ERC1155
      collection:
        type: string
        description: nft collection
        example: '0x4E1f41613c9084FdB9E34E11fAE9412427480e56'
      tokenId:
        type: number
        description: nft id
        example: '3048'
      code:
        type: string
        description: orders reponse code
        example: ''
      amount:
        type: number
        description: buy quantity
        example: '1'
      price:
        type: number
        description: unit price(decimals)
        example: '1000000000000'
  checkOrderRequest:
    type: object
    required:
      - orders
    properties:
      orders:
        type: array
        description: order list
        items:
          $ref: '#/definitions/buyItem'
  buyRequest:
    type: object
    required:
      - sender
      - balanceTokens
      - dustTokens
      - buy
    properties:
      sender:
        type: string
        description: buyer
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      balanceTokens:
        type: array
        description: list of paid assets
        items:
          $ref: '#/definitions/swapItem'
      dustTokens:
        type: array
        description: remaining assets reserve token
        example:
          - '0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE'
        items:
          type: string
      buy:
        type: array
        description: order list
        items:
          $ref: '#/definitions/buyItem'
  sellItem:
    type: object
    required:
      - tokenType
      - collection
      - collectionSlug
      - tokenId
      - amount
      - price
      - times
      - paymentAsset
    properties:
      tokenType:
        type: string
        description: nft type
        example: ERC721
        enum:
          - ERC721
          - ERC1155
      collection:
        type: string
        description: nft collection
        example: '0x4E1f41613c9084FdB9E34E11fAE9412427480e56'
      collectionSlug:
        type: string
        description: collection slug
        example: boredapeyachtclub
      tokenId:
        type: number
        description: nft id
        example: '3048'
      amount:
        type: number
        description: quantity
        example: '1'
      price:
        type: number
        description: unit price
        example: '1000000000000'
      times:
        type: number
        description: expired time(s)
        example: '604800'
      paymentAsset:
        type: string
        description: paymentAsset id detail response
        example: UGF5bWVudEFzc2V0VHlwZTo2MzM
  sellRequest:
    type: object
    required:
      - sender
      - market
      - sell
    properties:
      sender:
        type: string
        description: seller
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
      sell:
        type: array
        description: sell nft list
        items:
          $ref: '#/definitions/sellItem'
  offerRequest:
    type: object
    required:
      - sender
      - market
      - offer
    properties:
      sender:
        type: string
        description: offer
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
      offer:
        type: array
        description: make offer nft list
        items:
          $ref: '#/definitions/sellItem'
  signRequest:
    type: object
    required:
      - market
      - order
      - signature
    properties:
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
      order:
        description: sell or offer response makerOrder
        $ref: '#/definitions/makerOrder'
      signature:
        type: string
        description: signature data
        example: >-
          0x1cad209a2022747a0c1c538ee7d99fd1060fd378209a2022747a0c1c538ee7d99fd1060fd378
  cancelRequest:
    type: object
    required:
      - sender
      - address
      - tokenId
      - market
      - signature
      - code
    properties:
      sender:
        type: string
        description: canceler
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      address:
        type: string
        description: collection address
        example: '0x4Fabb145d64652a948d72533023f6E7A623C7C53'
      tokenId:
        type: number
        description: nft id
        example: '3048'
      market:
        type: string
        description: market
        example: looksrare
        enum:
          - opensea
          - lookrare
          - x2y2
      signature:
        type: string
        description: signature data only x2y2
        example: >-
          0x1cad209a2022747a0c1c538ee7d99fd1060fd378209a2022747a0c1c538ee7d99fd1060fd378
      code:
        type: string
        description: listings or offers reponse code
        example: ''
  swapRequest:
    type: object
    required:
      - sender
      - tokens
    properties:
      sender:
        type: string
        description: swap user
        example: '0x72f16Cae8F50Ad615AB5A8e231A496b2ace52532'
      tokens:
        type: array
        description: swap token list
        items:
          $ref: '#/definitions/swapItem'
  quote_request:
    type: object
    required:
      - chain
      - inTokenAddress
      - outTokenAddress
      - amount
      - gasPrice
      - slippage
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
      inTokenAddress:
        type: string
        description: token address
      outTokenAddress:
        type: string
        description: token address
      amount:
        type: string
        description: token amount
      gasPrice:
        type: string
        description: token amount
      slippage:
        type: string
        description: token amount
  swap_quote_request:
    type: object
    required:
      - chain
      - inTokenAddress
      - outTokenAddress
      - amount
      - gasPrice
      - slippage
      - account
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
      inTokenAddress:
        type: string
        description: token address
      outTokenAddress:
        type: string
        description: token address
      amount:
        type: string
        description: token amount
      gasPrice:
        type: string
        description: token amount
      slippage:
        type: number
      account:
        type: string
        description: token address
  get_transaction_request:
    type: object
    required:
      - chain
      - hash
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
      hash:
        type: string
  token_list_request:
    type: object
    required:
      - chain
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
  getBalace_request:
    type: object
    required:
      - chain
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
      account:
        type: string
        require: true
  create_wallet_request:
    type: object
    required:
      - chain
    properties:
      chain:
        type: string
        enum:
          - eth
          - bsc
          - polygon
          - avax
          - fantom
          - optimism
          - arbitrum
          - okex
          - xdai
          - heco
          - boba
          - aurora
          - cronos
          - harmony
          - kava
          - solana
          - ont
          - aptos
          - near
          - tron
        description: chain code
  checkOrderResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/checkOrder'
  buyResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        $ref: '#/definitions/buyTransactionData'
  collectionsResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/collections'
      next:
        type: string
        example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
  rankingsResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/rankings'
      total:
        type: number
        example: '100'
  ordersResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/orders'
      next:
        type: string
        example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
  detailResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        $ref: '#/definitions/detail'
  sellResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        $ref: '#/definitions/sellOrder'
  signResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
  cancelResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        $ref: '#/definitions/cancelTransactionData'
  nftsResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/nfts'
      next:
        type: number
        example: '2'
  offersResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/offers'
      next:
        type: number
        example: '2'
  listingsResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/listings'
      next:
        type: number
        example: '2'
  activityByAddressResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/activityByAddress'
      next:
        type: string
        example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
  activityByCollectionResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/activityByAddress'
      next:
        type: string
        example: MTAwMDAwMDAwMDAwMDAwMF8yNTQx
  swapResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/swap'
  quoteResponse:
    type: object
    required:
      - code
      - message
    properties:
      code:
        type: number
        description: >-
          response code, 0-success, -1-fail, 201-invalid params, 500-server
          error
        enum:
          - 0
          - -1
          - 201
          - 500
      message:
        type: string
        description: response message
        example: ok
      data:
        type: array
        items:
          $ref: '#/definitions/quote'
```