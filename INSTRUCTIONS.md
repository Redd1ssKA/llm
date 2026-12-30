# railgate-docs — инструкция по открытию архива

В репозитории лежит зашифрованный архив документации Rail Gate:

- `railgate-docs.tar.gz.enc` — архив (AES-256-CBC, PBKDF2, salt)
- `railgate-docs.tar.gz.enc.sha256` — контрольная сумма

**Пароль (код) в репозиторий не включён — передаётся отдельно.**

## Проверка целостности

```bash
sha256sum railgate-docs.tar.gz.enc
```

Ожидаемая сумма:

```text
a5666cba93101f493b885693c5a9685689c828a34c103f821e75d6afc34c008b
```

## Расшифровка

Параметры шифрования: `AES-256-CBC`, `PBKDF2`, `iter=200000`, `sha256`.

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -md sha256 \
  -in railgate-docs.tar.gz.enc \
  -out railgate-docs.tar.gz
```

Пароль вводится по запросу (или передаётся через `-pass`).

> Важно: параметры `-iter 200000` и `-md sha256` обязательны.
> Обычные архиваторы (7-Zip и т.п.) этот формат не открывают.

## Распаковка

```bash
tar -xzf railgate-docs.tar.gz
```

После распаковки появится каталог `railgate-docs/` с 10 основными md-файлами
и корпусами (Dev_KB, цикл, плагин, инфраструктура, аудит).

## Контроль после распаковки

```bash
cd railgate-docs
python3 scripts/validate_package.py
```

Ожидаемый результат: `SUMMARY {"fail": 0, ...}`.
