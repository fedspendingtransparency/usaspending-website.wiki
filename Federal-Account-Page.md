# Federal Account Page Visualizations

The federal account page contains:

* A [Sankey diagram](#sankey-and-narrative) and text narrative for the current fiscal year (not affected by filters)
* Spending Over Time
* Spending by Category
* Spending by Award

## Sankey and Narrative
The Sankey and text narrative do not respond to any filters.

### Unfiltered

GET `/federal_accounts/:id/`
* Where `:id` is the database primary key for this federal account.
* Despite the name, this API call will return margin information about the federal account: the account's name and fragments of its account symbol.

POST `/tas/balances/total/`

```
{
	"group": "reporting_period_start",
	"field": "gross_outlay_amount_by_tas_cpe",
	"aggregate": "sum",
	"order": ["reporting_period_start"],
	"filters": [{
		"field": "treasury_account_identifier__federal_account_id",
		"operation": "equals",
		"value": 2357
	}, {
		"field": ["reporting_period_start", "reporting_period_end"],
		"operation": "range_intersect",
		"value": 2017,
		"value_format": "fy"
	}]
}
```

**Rationale:** This API call returns only the Gross Outlay value for the federal account aggregated over the current fiscal year. The current API design is only capable of aggregating values for one field at a time, so this API call needs to be performed multiple times. This API call needs to be repeated with the following `field` values to obtain all the values required to generate the Sankey and text narrative:

* `budget_authority_unobligated_balance_brought_forward_fyb` - Balance brought forward (part 1)
* `adjustments_to_unobligated_balance_brought_forward_cpe` - Balance brought forward (part 2)
* `other_budgetary_resources_amount_cpe` - Other budgetary resources
* `budget_authority_appropriated_amount_cpe` - New appropriations
* `budget_authority_available_amount_total_cpe` - Budget Authority
* `obligations_incurred_total_by_tas_cpe` - Obligated balance
* `unobligated_balance_cpe` - Unobligated amount
* `gross_outlay_amount_by_tas_cpe` - Gross Outlay

*Note:* You must sum both balance brought forward values to get the full balance brought forward amount.

## Spending Over Time

## Spending by Category

## Spending by Award
