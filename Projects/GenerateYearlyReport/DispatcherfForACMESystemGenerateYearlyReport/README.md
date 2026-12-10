# Dispatcher - ACME Yearly Report

Reads every open WI4 work item from ACME System 1 and adds one item per client to `AcmeClientQueue` (Reference = WIID).

Flow (`Main.xaml`): read `Data\Config.xlsx` → open Edge and sign in (`acmeCreds`) → extract all pages of the Work Items table → read each client's TaxID, name, address and city → add the queue item → log out and close the browser.

See the README in the parent folder for the full process.
