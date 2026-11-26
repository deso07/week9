# Неделя 9 — депозит и share-токены

Сквозной проект курса Solana Builders: **Liquidity Vault** — программа на Anchor, которая принимает токены пользователей в общий «котёл» и выдаёт взамен share-токены (долю).

## В devnet

| | |
|---|---|
| Программа | [`12FLqpW7…`](https://explorer.solana.com/address/12FLqpW7BPwwfLxVk9zUtnK6gHPzNE17K6xBTGwu3jTF?cluster=devnet) |
| Тестовый токен | [`BPtqTk1S…`](https://explorer.solana.com/address/BPtqTk1SgAfJLHAcH7ixS7DKNbYexcjXhqpvbdD9osQ4?cluster=devnet) |
| VaultState | [`8nCKizEa…`](https://explorer.solana.com/address/8nCKizEaiU1x8gqzZPXyBKU4TWoLCvxqYkY2zrzeoZaL?cluster=devnet) |
| Хранилище токенов | [`GQAtqaE6…`](https://explorer.solana.com/address/GQAtqaE6e95qPF9rCtkoWgEierc16U1FpLfrR5VppLuh?cluster=devnet) |
| Share-токен | [`4VSb3FjA…`](https://explorer.solana.com/address/4VSb3FjAJ3LzrBh6PyKSZ55zKQNPGn5ukDDDsRebH421?cluster=devnet) |
| Карточка пользователя | [`4Z9z6E1R…`](https://explorer.solana.com/address/4Z9z6E1Rwpi72ntog9C6UVASW7nQNXoHsGACxr11KPHJ?cluster=devnet) |
| Транзакция `initialize_vault` | [tx](https://explorer.solana.com/tx/4oLVGa2pVqRDXi1vxuGXJ1ZbupkuRBR4dqeTjw6Qhmw8CDy4AN15i9ABxgYyHwWsQpKXddWSJSAdiM7BJJWEe8t4?cluster=devnet) |
| Транзакция `create_user_card` | [tx](https://explorer.solana.com/tx/L5cdEuhMZJS9BP6nzNnAXiFzkH89trbbvsNxn1oHSywWZzJEPD4qvaHSeaQYrLq7zmsqF2CW6CiTULE6SfeZWrB?cluster=devnet) |
| Транзакция `deposit(100)` | [tx](https://explorer.solana.com/tx/3W9wHqtevdoVFzQsq8F5vAWzywV3yzgfipidpMj7HW25NpbywdCV93Y7ogyebPY22fDqER9u6S5LCRmCoSZLzwPX?cluster=devnet) |

## Что сделано

`deposit(amount)` — пользователь вносит токены и получает share-токены. Внутри три шага:

1. Считаем shares: первый депозит **1 : 1**, дальше `shares = amount × total_shares / total_tokens`.
2. CPI `transfer_checked`: токены пользователя → хранилище (подписывает пользователь).
3. CPI `mint_to`: vault выпускает shares на кошелёк пользователя (подписывает **PDA vault** через seeds).

Пример из методички: в vault 1 100 токенов и 1 000 shares, новичок вносит 110 → получает 100 shares. Так пришедший позже не забирает доход тех, кто был раньше (проверено unit-тестом `later_deposit_is_proportional`).

Ошибки: `ZeroAmount`, `SharesTooSmall`, `MathOverflow`; без карточки — `AccountNotInitialized`.

## Схема аккаунтов

```
                 ┌──────────────────────────────┐
  admin ───────► │ VaultState  PDA ["vault", mint] │  admin, token_mint, total_tokens, total_shares
                 └──────┬───────────────┬──────────┘
          authority     │               │   mint authority
                        ▼               ▼
   vault_token_account PDA          share_mint PDA
   ["vault_tokens", mint]           ["share_mint", mint]
   (здесь лежат токены)             (квитанции-доли, 6 знаков)

  user ───────► UserCard PDA ["user_card", vault_state, user]   deposited, shares
```

| Аккаунт | Seeds | Владелец / authority | Что хранит |
|---|---|---|---|
| `VaultState` | `["vault", token_mint]` | программа | admin, токен, адреса хранилища и share-токена, `total_tokens`, `total_shares` |
| `vault_token_account` | `["vault_tokens", token_mint]` | PDA `VaultState` | внесённые токены |
| `share_mint` | `["share_mint", token_mint]` | PDA `VaultState` | share-токен (выпускает только программа) |
| `UserCard` | `["user_card", vault_state, user]` | программа | сколько пользователь внёс и сколько у него shares |

Хранилищем и share-токеном распоряжается PDA, у которого нет приватного ключа. Поэтому ни админ, ни кто-то другой не может забрать токены или напечатать shares в обход программы. Адрес карточки вычисляется из адреса пользователя, так что её всегда можно найти без списка всех пользователей.

## Запуск

```bash
npm install
anchor build
npm test                       # 8 тестов на локальном валидаторе
anchor deploy --provider.cluster devnet
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npm run devnet
```

`npm run devnet` создаёт тестовый токен, проходит весь сценарий недели и печатает ссылки на Explorer.

Файлы ключей (`*-keypair.json`, `id.json`) в репозиторий не попадают: они в `.gitignore`.
