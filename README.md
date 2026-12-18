# splits-waterfall

Waterfall contracts for the [Splits protocol](https://github.com/0xSplits/protocol).

[Docs](https://github.com/0xSplits/protocol/blob/main/docs/waterfall.md)

Install [foundry](https://github.com/foundry-rs/foundry#installation), then run `forge install` and `forge build` to compile the contracts.

## Known issues

### Reentrancy when paying out the native token

`waterfallFunds` and `waterfallFundsPull` have no reentrancy guard. On a waterfall that pays out the chain's native token (ETH on Ethereum), a recipient can call back into the waterfall while it is being paid. If the waterfall is holding balances that recipients have not yet withdrawn, a later recipient can be paid twice, out of those balances. The recipient left short cannot withdraw until the waterfall receives enough new funds to cover the difference.

**Who is affected.** A waterfall is at risk only if all of these are true:

- Its token is the native token. ERC-20 waterfalls are not affected, unless the token calls the recipient on transfer.
- One of its recipients is not trusted. This can be a contract, or a wallet that runs code when it receives funds.
- It holds unwithdrawn balances from the pull flow (`fundsPendingWithdrawal` is greater than zero).

**What to do.**

- Withdraw pull balances promptly. Anyone can call `withdraw(account)`, and the funds go to `account`.
- Use `waterfallFunds` to pay out. Use `waterfallFundsPull` only when a recipient cannot receive a direct payment.
- Do not rely on a waterfall whose recipients you do not trust.

**Status.** Deployed waterfalls are immutable, and no fix will be deployed.

Reported by Spley Security.

## lint

`forge fmt`

## test

`forge test` - compile & test the contracts

`forge t -vvv` - produces a trace of any failing tests
