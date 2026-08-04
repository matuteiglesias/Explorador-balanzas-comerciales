# Explorador de balanzas comerciales

> **Lifecycle: `candidate` — conditional revival**  
> Decision date: 2026-08-03 · Review cadence: consumer-triggered

This repository preserves an earlier exploratory surface for working with bilateral trade-balance data. It is retained for its historical implementation and domain ideas, but it is not currently maintained, verified, or declared authoritative for present-day trade data.

## Revival gate

Do not restart data ingestion, deployment, dependency work, or interface development until a proposal names:

1. the current consumer and decision they need to support;
2. the countries, products, classifications, years, and trade measure required;
3. the authoritative current data source;
4. why an existing trade-data tool or repository does not already satisfy the need;
5. the smallest reproducible output that would prove value;
6. the data-license, update-frequency, and publication requirements.

## Current interpretation

- Repository activity and automated commits do not prove that trade data is current or complete.
- Existing user-created data should be treated as historical until its source and cutoff are reconstructed.
- The repository is not current authority for official trade statistics, product classifications, exchange rates, or bilateral-balance methodology.
- No public deployment or canonical execution command has been verified as part of the 2026 lifecycle review.

## Allowed work while candidate

- preserve the code and data genealogy;
- document known sources, transformations, and historical outputs;
- identify a current consumer and compare available alternatives;
- prepare a bounded revival experiment.

Do not modernize the application or refresh large datasets merely because the repository can potentially be made operational again.
