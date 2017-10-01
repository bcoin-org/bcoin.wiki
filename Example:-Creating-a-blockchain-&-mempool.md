'use strict';

process.title = 'bcoin';


const assert = require('assert');
const MTX = require('bcoin/lib/primitives/mtx');
const FullNode = require('bcoin/lib/node/fullnode');
const consensus = require('bcoin/lib/protocol/consensus');
const co = require('bcoin/lib/utils/co');
const coin = require('bcoin/lib/coins/coins');

const node = new FullNode({
  network: 'regtest',
  db: 'memory',
  prefix: '/home/.bcoin/regtest',
  apiKey: 'bikeshed',
  nodes: '127.0.0.1',
  port: 48444,
  env: true,
  logFile: true,
  logConsole: true,
  logLevel: 'debug',
  persistent: true,
  workers: true,
  listen: true,
  plugins: [require('bcoin/lib/wallet/plugin')]
});

process.on('unhandledRejection', (err, promise) => {
  throw err;
});

(async function connection() {
  await node.open();
  await node.connect();
  await node.pool.connect();
  node.pool.startSync();
  consensus.COINBASE_MATURITY = 0;
})().then(async function miner() {
  const tip = node.chain.tip;
  const job = await node.miner.createJob(tip);
  const entry = await node.chain.getEntry(node.chain.tip.hash);
  const block = await node.miner.mineBlock(entry);
  await node.chain.add(block);
  await node.relay(node.chain.db.state.tx);
});

