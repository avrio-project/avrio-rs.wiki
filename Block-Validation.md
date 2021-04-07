# Old full validation method:
- See if we have the block
- check the network ID
- check the hash
- See if we have the block in checkpoints
- If genesis:
  - see if we have the block in the preset genesis blocks
  - check if the prev block hash is 00000000000
  - Check the account does not exist (if height=0)
- Else:
  - If it is 'confirmed' validate it has enough, valid fullnode signatures for its epoch
  - Get the block at block.height - 1, check if 'prev hash' = the got block
  - Check the account exists
  - If it is a receive block: check the block's signature
  - Check if block.timestamp - delta_limmit <= time.now <= block.timestamp + delta_limmit (check it is not too far in the past or future)
  - Check block<sub>n</sub>.timestamp > block<sub>n - 1</sub>.timestamp
  - Check every txn is valid

# New full method:
- Check version tags are supported by our node software
- Check network tag is correct
- Check block hash
- Check if we have the block, in raw files or in checkpoints

- If height = 0:
  - Check if prev hash == "00000000000"
  - Check if we have a preset genesis block for that chain, if we do make sure they are the same
  - Check if the account already exists (ensure it does not)
  - Check if the block is a Send block
  - Make sure there are no transactions in the block
  - check block signature
- Else:
  - Check account *does* exist
  - Get block at height block.height - 1 for block.chain_key 
  - Make sure got block (call it prev_block).hash = block.prev_hash
  - Check block's timestamp is not `transaction_timestamp_max_offset` in the future or past
  - Check block's timestamp is above the previous block/ prev_block
  - Check block.txn.len() <= 10
  - For each transaction, validate it
  - If Send block:
    - Check signature
  - Else:
    - Check we have the Send block for this block
    - Check all block.txns.recieve_key == block.chain_key

# Thin mode:
- Check block hash
- Check for conflicting block
- Check all signatures
- Perform minimal transaction validation