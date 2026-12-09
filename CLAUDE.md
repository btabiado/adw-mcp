# Working rules for Claude sessions

## Always name ADW products

Whenever you mention an AlpineDataWorks product ID (ADW-###) to the founder, in chat, reports,
status files, PR titles or PR descriptions, put the product's name in parentheses right after it:

    ADW-1040 (Berlin Citizen Sensor Network Activity)
    ADW-356 (Global Volcanic Alert Level Index)

Take the name from `src/data/product_registry.json` in btabiado/adw-api (`name` field), or the
live `/v1/products` list. Never guess a name; if you cannot find it, say "name not found".
