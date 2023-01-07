To add costs for subscription and delivery, you can use a template like the one on this page in the additional costs field.<br>
This template are made for use with Modstrøm Klima Plus in DinEl delivery area.<br>
Subscription prices are pr. month or pr. year, so they are a calculated average as every calculation are made pr. kWh.

_ALL prices are to be entered **WITHOUT** VAT!_

These extra properties can be used in the templates:
| Property | Description |
|---|---|
| now | The current timestamp object |
| tariffs | Dictionary containing all tariff data |

### Using automatic tariff data
If you are using automatic fetching of tariff data, the only additional costs that are needed would be if your electrical company implies some extra charges/fees - all net fees are added automatic.

A template would then look something like this

`{{0.03544|float}}`

The `0.03544` is the extra fee added from the electrical company - in this case `Norlys` is the electrical company and the contract is for `FlexEl`.<br/>
You can find these numbers in your contract with your electrical company, on the company home page or your could find them on https://elspotpris.dk

### Example template for extra costs
```
{% set costs = {
    "elafgift": 0.763,
    "nettarif_lav": 0.1636,
    "nettarif_spids": 0.4537,
    "abonnement_net": 0.09425,
    "eltillaeg_ellev": 0.07,
    "abonnement_ellev": 0.725
    } %}

{% if now().month >= 10 or now().month < 4 %}
  {% if now().hour >= 17 and now().hour < 20 %}
{{
  costs.elafgift + 
  costs.nettarif_spids + 
  costs.abonnement_net + 
  costs.eltillaeg_ellev + 
  costs.abonnement_ellev
}}
  {% else %}
{{
  costs.elafgift + 
  costs.nettarif_lav + 
  costs.abonnement_net + 
  costs.eltillaeg_ellev + 
  costs.abonnement_ellev
}}
  {% endif %}
{% else %}
{{
  costs.elafgift + 
  costs.nettarif_lav + 
  costs.abonnement_net + 
  costs.eltillaeg_ellev + 
  costs.abonnement_ellev
}}
{% endif %}
```