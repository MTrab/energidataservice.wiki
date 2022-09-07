To add costs for subscription and delivery, you can use a template like the one on this page.<br>
This template are made for use with Modstrøm Klima Plus in DinEl delivery area.<br>
Subscription prices are pr. month or pr. year, so they are a calculated average as every calculation are made pr. kWh.

_ALL prices are to be entered **WITHOUT** VAT!_

```
{% set costs = {
    "elafgift": 1.12875,
    "nettarif_lav": 0.1112,
    "nettarif_spids": 0.3462,
    "abonnement_net": 0.1178,
    "eltillaeg_ellev": 0.10,
    "abonnement_ellev": 0.10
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