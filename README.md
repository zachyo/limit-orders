# Uniswap v4 Take Profits Hook

This project implements a "Take Profits" or limit order functionality on Uniswap v4 using a hook. It allows users to place orders that are automatically executed when the pool's price reaches a certain tick.

## Overview

The `TakeProfitsHook.sol` contract enables users to create limit orders for a specific Uniswap v4 pool. When a user places an order, they specify the token amount to sell, the direction of the trade, and the target price (as a tick). In return for their deposited tokens, they receive an ERC1155 token that represents their position in the order.

The hook listens to swaps happening on the pool. After each swap, it checks if the price movement has crossed the target tick of any pending orders. If so, it executes the order by swapping the user's deposited tokens. The user can then redeem the output tokens of the swap by burning their ERC1155 position token.

## How It Works

### 1. Placing an Order (`placeOrder`)
- A user calls `placeOrder` specifying the pool, the amount of input tokens, the direction of the swap (`zeroForOne`), and the `tickToSellAt`.
- The hook contract takes custody of the user's input tokens.
- The user is minted an ERC1155 token. The ID of this token corresponds to the specific order (pool, tick, direction), and the amount of tokens minted equals the amount of input tokens they deposited. This token acts as a claim check for their order.

### 2. Order Execution (`afterSwap`)
- The hook is registered with `afterSwap` permissions on the pool.
- After any swap on the pool, the hook's `_afterSwap` function is called.
- It compares the pool's tick before and after the swap.
- If the price has crossed the tick of a pending order, `tryExecutingOrders` is triggered.
- `executeOrder` then performs a swap on the pool using the tokens deposited by the user who placed the order.

### 3. Redeeming a Filled Order (`redeem`)
- Once an order is executed, the output tokens from the swap are held by the hook contract in `claimableOutputTokens`.
- The user who placed the order can call `redeem`, providing their ERC1155 claim token.
- The hook calculates their share of the output tokens, burns their ERC1155 tokens, and transfers the output tokens to them.

### 4. Cancelling an Order (`cancelOrder`)
- If an order has not yet been executed, the user can cancel it by calling `cancelOrder`.
- This burns their ERC1155 claim token and returns their original deposited input tokens.

## Contracts

- **`src/TakeProfitsHook.sol`**: The main hook contract that implements the limit order logic. It inherits from `BaseHook` and `ERC1155`.
- **`test/TakeProfitsHook.t.sol`**: The test suite for the hook, written using Foundry. It covers placing, executing, redeeming, and canceling orders.
