---
title: Manage networks and RPC endpoints
description: Enable networks, add custom chains, manage RPC endpoint order, and set connected-app routes in Wren.
sidebar:
  label: Networks
  order: 2
---

Open **Control center** → **Networks** to manage EVM networks. Wren can use a network only when the network and at least one connected RPC endpoint are enabled.

:::caution[Check every network and endpoint]

Wren `0.1.13` has no independent security audit. Check the chain ID, endpoint host, and connection status before you enable a network or approve a dapp-requested network. The RPC receives your network requests.

:::

## Enable or disable a network

1. Open **Control center**.
2. Select **Networks**.
3. Select **All** to include disabled networks, or **Active** to show enabled networks.
4. Use the toggle beside a network to enable it.
5. Open the network row and check its **RPC endpoints**.
6. Enable at least one endpoint when its toggle is off.

**Mainnet** is always enabled and cannot be removed. Enable other built-in networks from the same list.

To disable a network, use its toggle again. Wren moves a connected app that uses the disabled network to **Mainnet**. Check each connected app after you disable a network.

## Set a connected-app network route

Wren does not use one wallet-wide network switch. Each connected app has its own default network route.

1. Open **Control center**.
2. Select **Connected apps**.
3. Select the app.
4. Select an enabled network under **Default network**.

A known app can switch its route to another enabled chain without another approval screen or account exposure. Wren rejects switches for unknown apps, unknown chains, or disabled chains.

If you remove or disable the network that an app uses, Wren changes that app's route to **Mainnet**. Verify the route before you approve the next request.

## Add a custom network

Use a trusted chain definition and an RPC endpoint that you have checked independently.

1. Open **Control center** → **Networks**.
2. Select **Add**.
3. Enter **Network name**.
4. Enter the numeric **Chain ID**.
5. Enter **Native currency** and **Decimals**.
6. Enter the first RPC URL under **RPC endpoints**.
7. Add an optional **Block explorer** URL.
8. Turn on **Test network** when the chain is a test network.
9. Select **Add network**.

Each network needs one to five RPC endpoints. Manual endpoint entries can use `http://`, `https://`, `ws://`, or `wss://`. Wren does not allow an endpoint that points back to its own local provider at port `1248`.

When a dapp requests a new network, the editor shows **Requested by** and the requesting origin. Verify the origin, chain ID, network details, and RPC URL before you select **Add network**. Dapp-requested RPC URLs must use HTTPS and must not contain credentials.

## Edit a network

1. Open **Control center** → **Networks**.
2. Select the network row.
3. Review **Chain ID** before you change any other field.
4. Edit **Network name**, **Native currency**, **Decimals**, **RPC endpoints**, or **Block explorer** as needed.
5. Use **Use this network** to change network availability.
6. Select **Save changes**.

The existing **Chain ID** is read-only in the editor. If you need a different chain ID, add a new network and verify its details.

Select **Cancel** to discard field changes. Mainnet has no **Remove network** action.

![The Wren network editor shows the chain ID, RPC endpoint statuses and order controls, and the Use this network toggle.](../../../../assets/docs/wren-network-editor.png)

## Manage RPC endpoint order

Wren tries enabled endpoints in their displayed order. It tries the next enabled endpoint only when the current endpoint fails.

Each row shows a status such as **Connected**, **Checking connection…**, **Can’t connect**, **Not checked**, or **Off**.

1. Edit an RPC URL. Leave the field to apply it.
2. Use **Enable RPC endpoint 1** or **Disable RPC endpoint 1** for the matching row number.
3. Use the up and down controls to change the order.
4. Select **Add RPC** to add an endpoint.
5. To remove an extra endpoint, use **Remove RPC endpoint 2** or the matching row control.

Wren keeps the first row and allows up to five endpoints. After a URL or order change, check the status. Stop if it shows **Can’t connect** or reports the wrong chain ID.

Check endpoint hosts and order before relying on automatic failover.

## Recheck an OP Stack funding failure

On recognized OP Stack networks, approval requires fresh L1 fee evidence. If **Send** shows **Funding check unavailable**:

1. Check the RPC endpoint.
2. Select **Recheck**.

Wren refreshes the gas estimate, L1 fee, and balance. It does not sign or broadcast while required evidence is missing or invalid.

For method-level and local-provider behavior, read Wren's [RPC compatibility reference](https://github.com/jorphex/wren/blob/main/RPC_COMPATIBILITY.md). To manage account permissions before you change a route, see [Manage accounts and signers](/docs/use-wren/accounts/).
