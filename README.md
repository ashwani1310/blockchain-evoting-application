# Blockchain E-Voting Prototype

A student prototype of an electronic voting system. A voter confirms their identity with a one-time password, the browser signs the vote, and Python nodes verify it and add it to a simple blockchain.

## How it works

1. The PHP pages in `src/frontend` look up the voter and send a one-time password by SMS.
2. The browser signs the vote (ECDSA, secp256k1) and posts it to the Flask service in `src/blockchain/voting.py`.
3. `new_client.py` receives broadcast votes and queues them in Kafka. `new_consumer.py` verifies signatures and counts confirmations in MongoDB.
4. `miner.py` groups confirmed votes into blocks with a small proof of work. `blockclient.py` and `blockconsumer.py` handle new blocks from other nodes.

## Configuration

SMS credentials are read from the `SMS_USERNAME` and `SMS_PASSWORD` environment variables. The code also expects local MySQL, MongoDB and Kafka servers, and node addresses are set in the Python files.

## Known limitations

This is a learning project and **must not be used for real elections**. Among other problems:

- SQL queries are built from user input, so the PHP pages are open to SQL injection.
- One-time passwords are four digits from a non-cryptographic random generator.
- The block hash does not cover the vote data, so changes to stored votes would not be detected.
- It targets old versions of its libraries and is not maintained.

`way2sms-api.php` and `jsrsasign-all-min.js` are third-party code.
