# Abstract
This is the block propagator integration test guide.

# Getting started
- ### Running Statistics Server
    
        $ go run tools/statistics/statistics_server.go -listen [address:port] -refresh [interval(s)]
        
    **-listen**: statistics listen address, default 0.0.0.0:8080
        
    **-refresh**: statistics data refresh interval(s), server will only keep the last {refresh} data
        

- ### Update Justitia BlockChain Config (config.yaml)
    - config the block produce interval to 120s (as: we need to establish the connection before produce the first block)

    - enable the debug option of the block propagator p2p (*general.p2p.block.DebugP2P=true*)
    
    - config the debug server (*general.p2p.block.DebugServer={statistics server addr}*)
   
    - config the persistent peers (*general.p2p.block.PersistentPeers={any peer address}*)
    
    (**Caution:** you should disbale the blockSyncer/tx propagator p2p debug option, and not config any persistent peers for blockSyncer/tx propagator p2p)

- ### Running Justitia BlockChain Main Program
    [Justitia BlockChain Running Guide](https://github.com/DSiSc/justitia )

- ### Check Test Result

    1. running block_integration_test_tool
            
            go run test/block_propagator/block_integration_test_tool.go -server [address:port] -nodes [nodeCount]
   
       **-server**: Statistics server address, default localhost:8080
       
       **-nodes**: Number of the peer
    
    2. check block_integration_test_tool return value
    
        **0(test pass)**:
            
            1. Any two peers are reachable
            2. All peers have same block height
        
        **1(not pass)**:  you should check all statistics data to find the problem
                
            1. Exist two peers are unreachable
            2. Exist peer with a lower height than other peers
            
# Tools Detail

## block_integration_test_tool

Analysis the data in statistics_server, and check the correctness of the block propagator p2p.

- ### usage
        go run test/block_propagator/block_integration_test_tool.go -server [address:port] -nodes [nodeCount]
           
   **-server**: Statistics server address, default localhost:8080
   
   **-nodes**: Number of the peer


- ### result check
    
    1. check the reachability of the net
    2. check the block height 

- ### report
    
    1. tool will generate a report of the time to broadcast a block to each peer     