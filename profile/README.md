<picture>
    <source media="(prefers-color-scheme: dark)" srcset="mark-dark.svg">
    <img src="mark-light.svg" alt="" width="48" height="52">
</picture>

# Precision Soft

**Software built with precision.**

We build software for growing businesses. We plan changes, build features and review code, so your system stays robust and efficient as your business grows.

[Website](https://precision-soft.com) · [Consulting](https://precision-soft.com/consulting) · [Development](https://precision-soft.com/development) · [Contact](https://precision-soft.com/contact)

## Our products

### Precision ERP

An ERP for companies that sell, store and ship goods, offered as a service. Purchasing, receiving, stock, picking on handheld scanners, couriers and reports work together in one system.

```mermaid
flowchart LR
    subgraph Sold
        order[Order] --> price[Price and VAT]
    end
    subgraph Prepared
        stock[Stock reserved] --> picking[Picked and packed]
    end
    subgraph transit [On its way]
        courier[Courier] --> invoice[Invoice] --> tracking[Tracked to the door]
    end
    price --> stock
    picking --> courier
```

[See what it does](https://precision-soft.com/erp) · [Talk to us](https://precision-soft.com/contact)

### Melody

The open source Go framework that Precision ERP is built on, for applications that have both an HTTP and a command-line side. It has a published support policy, so you know how long each major version is maintained.

[About Melody](https://precision-soft.com/melody) · [Documentation](https://precision-soft.com/melody/docs) · [Repository](https://github.com/precision-soft/melody)

## Open source

Our libraries are public and MIT licensed, so you can check our work before you call us.

| Project                                                                                     | Language | What it does                                                                                   |
|---------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------------------------|
| [melody](https://precision-soft.com/open-source/melody)                                     | Go       | A framework for web and CLI applications, with explicit configuration and deterministic wiring |
| [git-audit](https://precision-soft.com/open-source/git-audit)                               | Go       | Checks GitHub releases against `CHANGELOG.md` and keeps the release notes in sync              |
| [symfony-doctrine-audit](https://precision-soft.com/open-source/symfony-doctrine-audit)     | PHP      | Records every change Doctrine ORM flushes for the entities you mark as auditable               |
| [symfony-doctrine-encrypt](https://precision-soft.com/open-source/symfony-doctrine-encrypt) | PHP      | Encrypted Doctrine field types, including a deterministic one you can still search             |
| [symfony-console](https://precision-soft.com/open-source/symfony-console)                   | PHP      | Generates crontab, Supervisor, systemd and Kubernetes configs from your Symfony commands       |
| [symfony-phpunit](https://precision-soft.com/open-source/symfony-phpunit)                   | PHP      | Testing helpers for Symfony and PHPUnit, built on Mockery                                      |
| [doctrine-utility](https://precision-soft.com/open-source/doctrine-utility)                 | PHP      | Repository base classes, query filters, join helpers and common entity traits                  |
| [doctrine-type](https://github.com/precision-soft/doctrine-type)                            | PHP      | Doctrine DBAL types for MySQL `ENUM` and `SET` columns                                         |
