# new_projec
1. Gaps in Mfasha v1
Gap	Why it matters in Rwanda
No sales or POS screen	Traders record stock but have no fast way to sell
No EBM / RRA link	VAT-registered businesses must issue EBM receipts, so they'd need a second system
Online only	Internet and power cuts stop work
Only MoMo verification	Airtel Money, bank and cash are ignored
No customer credit tracking	Giving goods on credit (ideni) is the biggest cash flow problem for shops
English-style desktop UI	Many owners use only a phone and speak Kinyarwanda
No payroll or tax help	Accountants still need other tools
2. Positioning

Mfasha: the business assistant for Rwandan SMEs. Sell, get paid, track stock, stay compliant, all from your phone, in Kinyarwanda, even offline.

Pick one first customer and do them very well: small and medium shops and wholesalers. They need all three of your user types (shopkeeper, stock manager, accountant) and have the most pain. Traders, hotels and cooperatives can come later.

3. Modules

Phase 1: Core (replace paper and WhatsApp)

Sales/POS: quick sale screen, barcode or search, cash/MoMo/Airtel/credit, receipts, refunds.
Inventory: stock in/out, low-stock alerts, expiry dates, stock counts that show differences, multiple shops or stores.
Customer credit book (Debtors): who owes what, due dates, SMS and WhatsApp reminders, payment history.
Supplier and purchases: purchase orders, what you owe suppliers, price history.
Expenses and cash flow: daily cash summary, profit per day, per product and per month.
Mobile money: MoMo and Airtel confirmation matched to sales automatically.
Roles: owner, cashier, stock manager, accountant, with an audit log of who changed what. This helps against staff theft.

Phase 2: Compliance (what makes you different)

EBM 2.1 / VSDC integration: certified receipts and invoices. This is the biggest barrier for competitors and the biggest value for customers. Confirm with RRA what certification you need first.
VAT and tax reports: VAT summary by period, with the 18% standard rate, prepared for filing.
Accountant portal: one accountant manages many client businesses, with read access, adjustments and a closing checklist.
Payroll: PAYE and RSSB contributions, payslips.

Phase 3: Growth

Business health score and credit profile: sales history that banks, SACCOs and microfinance can use for loans. This solves "no access to loans" for informal traders and could become a revenue stream.
Smart suggestions: "you will run out of sugar in 5 days", "these 12 items haven't sold in 60 days".
Supplier marketplace and group buying for small shops.
Cooperative and ikimina/SACCO module: contributions, loans, and member records.
Multi-branch and e-commerce for growing businesses.
4. Design rules for Rwanda
Offline-first. Save to the phone, sync later. Don't treat this as a nice extra; it is the core architecture.
Mobile-first, lightweight. A cheap Android phone and slow data should still work. Consider a PWA first, and a native app later.
Kinyarwanda, English and French. Use simple words and icons.
Voice and photo input. Snap a supplier invoice and let it fill in the entries.
WhatsApp and SMS for reminders, receipts and reports to the owner.
USSD or a very simple mode later for feature-phone users.
Zero training: a new shop should make its first sale within 10 minutes of signing up.
5. Technical outline
Frontend: a PWA (React or similar) with local storage (IndexedDB) and a sync queue.
Backend: API plus PostgreSQL, multi-tenant (one account, many organizations, which you already have).
Integrations: MTN MoMo API, Airtel Money API, EBM/VSDC, SMS gateway, WhatsApp Business API.
Hosting: consider a regional cloud setup for lower latency and data protection compliance. Check Rwanda's data protection law.
Security: role-based access, encrypted backups, audit logs, strong login for owners.
6. Business model
Free tier: one shop, limited products and users, so traders can start without risk.
Paid monthly or yearly plans: shops, multi-branch, accountant plans.
Transaction or EBM add-on fees, and SMS/WhatsApp credits.
Partnerships: banks, microfinance, SACCOs and telecoms (credit scoring, payments) and university and TVET training (Butare and the University of Rwanda are a good first network).
Keep pricing very low in RWF. Customers usually think about it in terms of one day's sales.
7. Risks to plan for
Trying to build everything at once. Release Phase 1 in 3 to 4 months and test with 5 to 10 real shops before adding more.
Compliance changes. EBM specs and tax rules change, so build that integration as a separate, easy-to-update layer.
Trust and data loss. Offer exports and backups, since business owners fear losing records.
Support. Local WhatsApp support and a few trained agents will matter as much as the software.
Competition. OTO, Kayko, and Odoo-based EBM tools exist. Beat them on simplicity, price, offline use, and the debtors and loan-ready history features.
8. Suggested roadmap
When	Goal
Month 0 to 1	Visit 10 shopkeepers, wholesalers and accountants in Huye and Kigali. Learn how they work today.
Month 1 to 4	Build MVP: POS, inventory, debtors, expenses, MoMo, roles, offline
Month 4 to 6	Pilot with 10 to 20 shops, fix problems, track daily use
Month 6 to 10	Add EBM, VAT, accountant portal, payroll
Month 10+	Credit profile, partnerships, multi-branch, marketplace
Questions that will shape the plan
Do you plan to build this alone, with a team, or with developers you hire? That decides how small Phase 1 should be.
Which technology did you use for v1? Can any of it be reused?
Do you already know some shop owners or accountants you could test with?

Once you answer, I can write this up as a full project document with feature lists, database design, screens, and a task plan. Would you like that?

generate detailed plan do
