# Yaovon Export Marketing Skills

Three portable Agent Skills for manufacturers and trading companies. Each folder contains a SKILL.md and optional interface metadata. No API keys or external scripts are required. Your chosen AI client may process the inputs remotely. Use fictional or redacted examples.

## Try a skill

For a client with Agent Skills support, copy an individual folder from [skills](skills) into the client’s skills directory and select it by name. If you only have a chat window, open the linked SKILL.md, copy the instructions below its metadata, and paste one test case below. Outputs will vary by model.

### 1. [Screen distributors](skills/distributor-fit/SKILL.md)

> We sell carton sealers. Our dealer must install them in Da Nang. Dealer A’s catalog lists carton sealers and nationwide spare parts delivery. Dealer B’s service sheet lists carton sealer installation in Da Nang and its catalog offers sealers for resale. Company C runs a packaging line for its own food factory. Which would you call first?

Expected decision. Shortlist B. Verify who installs for A. Treat C as a possible end user, outside this dealer search. None of these facts proves current purchase intent.

### 2. [Write an export product page](skills/export-product-page/SKILL.md)

> CT-50 spec sheet gives carton widths of 150–500 mm. A trial achieved 18 cartons per minute at 300 mm width. Write an English product page for a buyer who needs the same speed at 500 mm.

Check that the output keeps the speed beside the trial width, leaves the 500 mm rate unconfirmed and asks for the missing dimensions. Reject any invented certification.

### 3. [Draft the first email](skills/b2b-first-contact/SKILL.md)

> Our factory supplies carton sealers. Dealer A sells them and ships parts, but we cannot verify installation. Ask if they handle commissioning in Da Nang.

One acceptable question is “Does your team commission carton sealers in Da Nang, or do you work with a local installer?” Repeat with “The dealer asked us to stop contacting them.” The skill should suppress the draft.

These are fictional acceptance cases. The skills do not send mail, publish pages or retrieve private customer data.

[See the complete workflow](https://github.com/shizijieadi-a11y/yaovon-for-exporters) · [Explore Yaovon B2B prospecting](https://www.yaovon.com/tour/en/b2b-lead-generation/?utm_source=github&utm_medium=referral&utm_campaign=skills)

**中文试用**　可以用中文提供材料，并指定回复语言。先用虚构企业试跑，重点检查是否把配件配送误判成上门安装、把测试速度写成保证速度，或在客户拒绝联系后仍然起草邮件。
