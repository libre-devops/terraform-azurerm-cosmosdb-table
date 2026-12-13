# Changelog

All notable changes to this module are recorded here.

## 5.0.0

### Changed
- Requires azurerm `>= 5.0.0, < 6.0.0`. The module's major version now follows azurerm's, as the
  other Libre DevOps modules' do, so there are no 2.x to 4.x releases. azurerm 5 did not change
  `azurerm_cosmosdb_table`, so the inputs are the same.
- The examples register `Microsoft.DocumentDB`, since azurerm 5 registers no resource providers by
  default, and take the cosmosdb-account module from the registry at `~> 5.0` and the rg module at
  `~> 5.0`.

## 1.0.0

### Added
- API for Table tables keyed by name, in an existing Cosmos DB account passed by id, made through
  Azure Resource Manager so they work with key based authentication off.
- Manual throughput or an autoscale ceiling per table on a provisioned account, validated to their
  steps, and neither on a serverless one.
- Table names validated to the rule Table Storage shares, and a check warning on names that differ
  only in case.
