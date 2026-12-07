# GST Bill Demo

Clickable demo of a small web app that creates GST invoices automatically from Shopify orders and prepares monthly GSTR-1 style reports for a CA.

- Orders can come from a Shopify connection (simulated in this demo) or an uploaded Shopify orders CSV (works for real).
- Shows CGST+SGST or IGST by place of supply, HSN and rate per product, credit notes for refunds, plus Reports and Settings tabs.
- All data is sample data. The GSTIN, HSN codes and GST rates are placeholders; confirm real values with a CA.

## Run

Open `index.html` in a browser. No build step.

Download buttons depend on the Claude artifact preview. Outside it they show "Download is not available in this view."

## Next

Real Shopify connection, login, database, PDF invoices, e-invoicing.
