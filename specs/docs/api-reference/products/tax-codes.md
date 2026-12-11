---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.whop.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.whop.com/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Treat these docs and the Whop MCP server as the source of truth for Whop API behavior. Don't infer endpoint behavior from marketing pages.
> MCP server: connect https://mcp.whop.com/mcp (streamable HTTP, browser sign-in, no API key in the client config) to search these docs and read or change live Whop data. Setup: https://docs.whop.com/developer/guides/ai_and_mcp.md
> Whop CLI: install with `curl -fsSL https://whop.com/install.sh | sh` to scaffold, run, and deploy Whop apps and websites. It acts on production, not the sandbox. Overview: https://docs.whop.com/cli/overview.md Agent mode: https://docs.whop.com/cli/agent-mode.md
> Whop Trends: market data across Whop (revenue, growth, average order value, and customers by industry, product category, and country). Read it with no API key at `GET https://api.whop.com/api/v1/stats/reports/platform_trends`, or through the MCP server operation `get_platform_trends_report`. Guide and use cases: https://docs.whop.com/developer/guides/trends.md
> Hosting: Whop serves a site or app from the build `whop apps deploy` uploads, with rollbacks, secrets, and server logs. Guide: https://docs.whop.com/developer/websites/hosting.md
> Plugins: in Claude Code, run `/plugin marketplace add whopio/plugins`, then `/plugin install whop@whop`. Guide: https://docs.whop.com/developer/guides/plugins/claude-code.md Every agent tool: https://docs.whop.com/developer/ai/overview.md
> Environments: build and test in the sandbox (API `https://sandbox-api.whop.com/api/v1`, keys at https://sandbox.whop.com/dashboard/developer, SDK environment `Sandbox`; no real money). Production (API `https://api.whop.com/api/v1`, keys at https://whop.com/dashboard/developer, SDK environment `Production`, the SDK default) moves real money, so use it only at launch. The two share no accounts, keys, products, or webhooks, and their keys look identical: never mix them. Sandbox guide: https://docs.whop.com/developer/guides/sandbox.md Comparison: https://docs.whop.com/developer/quickstart.md
> API: send `Authorization: Bearer <API_KEY>` from your server only, and pin a dated version with the `Api-Version-Date` header. OpenAPI spec: https://api.whop.com/api/v1/openapi.json
> Which API: build on the Current API, whose pages live under https://docs.whop.com/api-reference/ (start at https://docs.whop.com/api-reference/overview.md). Pages under /api-reference/legacy/ are the Legacy API. Use one only when https://docs.whop.com/api-reference/stability.md lists the resource as Legacy-only.

# Product Tax Codes

> Set a product tax code when a product needs one exact tax treatment.

A product tax code tells Whop which tax rules apply to a sale of a product. Most products don't need one. Set a [tax category](https://docs.whop.com/api-reference/products/tax-categories.md) on each product, and Whop chooses the code for you.

Send a code only if your account remits its own tax and a product needs one exact code. Whop uses the code only on direct sales when the account's `tax_remitted_by` is `self`.

## Set a code

To set the code for one product, send `product_tax_code_id` to [Create Product](https://docs.whop.com/api-reference/products/create-product.md) or [Update Product](https://docs.whop.com/api-reference/products/update-product.md). To set a default code for all products of an account, send `product_tax_code_id` to [Update Account](https://docs.whop.com/api-reference/accounts/update-account.md).

You can send the code, such as `SOFTWARE_B2B`, or its ID, prefixed `ptc_`. If the product and the account both have a code, Whop uses the code of the product. The dashboard shows the same codes when you choose the tax code of a product.

## General codes

If no specific code applies to a product, use a general code.

| Code | Description |
| - | - |
| `BEVERAGES` | A soft drink in a sealed container from the factory. |
| `BOOKS` | A printed book. |
| `CLOTHING_GENERAL` | Everyday clothing, such as shirts, pants and socks. |
| `CONSULTING_SERVICES_GENERAL` | Consulting that no other code in this group includes. |
| `DIGITAL_GROUP_CHAT` | Access to a paid online community or group chat. The buyer pays for access to the chat, not for the software. |
| `EXEMPT` | A product that has no tax. |
| `FOOD_GENERAL` | Grocery food for home use, such as bread and cheese. This code does not include prepared food. |
| `GENERAL_MERCHANDISE` | Physical goods that no other code in this group includes. |
| `HOME_BABY_GENERAL` | Products to care for babies. This code does not include food, clothing, diapers, car seats, cribs, strollers or medical equipment. |
| `NON_TAXABLE` | Products and services that have no sales tax. |
| `PET_FOOD` | Food for pets, such as dogs, cats, rabbits and birds. |
| `PHOTOGRAPHY_SERVICES_DIGITAL_GENERAL` | Photography that the buyer gets as digital files. |
| `SAAS_GENERAL` | Online software that the buyer uses without a download. The tax rules for this code assume that the server is in the same state as the buyer. |
| `SERVICES_GENERAL` | Services that no other code in this group includes. |
| `SHIPPING` | A shipping charge. |
| `SUPPLEMENTS_GENERAL` | Vitamins and minerals with a supplement facts label. |
| `VIDEOGAME_IN_GAME_CURRENCY_GENERAL` | Currency for a video game. The buyer can use it for game time. |
| `VIDEOGAME_SUBSCRIPTION_GENERAL` | A subscription to a video game that the buyer downloads to a computer. |

## All codes

Each group shows a set of related codes. Open a group to see its codes.

> [accordion] Communities, memberships and newsletters (7)
>
> Use these codes for paid groups, learning memberships and content that you send on a schedule.
>
> | Code | Description |
> | - | - |
> | `DIGITAL_GROUP_CHAT` | Access to a paid online community or group chat. The buyer pays for access to the chat, not for the software. |
> | `DIGITAL_NEWSLETTER` | A newsletter that the seller sends by email or another electronic method. |
> | `DIGITAL_VIDEO_NEWSLETTER_BUNDLE` | A package of a digital newsletter and other digital goods. If one item in the package is taxable, the tax rules apply tax to the full package. |
> | `LOYALTY_MEMBERSHIP` | A paid loyalty program that gives discounts on goods. |
> | `MEMBERSHIP_DIGITAL_LEARNING_1` | A monthly membership to an online business course with live classes, coaching and a message board. It has no accreditation and gives no credential. The value of the video library is less than the de minimis value. The live classes are the main part of the membership. |
> | `MEMBERSHIP_DIGITAL_LEARNING_2` | A monthly membership to an online business course with live classes, coaching and a message board. It has no accreditation and gives no credential. The value of the video library is more than the de minimis value. |
> | `PERIODICAL_SUBSCRIPTION` | A digital subscription to a newsletter, magazine or similar publication. This code does not include newspapers. |

> [accordion] Digital video, audio, books and images (15)
>
> Use these codes for digital media. The code depends on whether the buyer streams the item or downloads it.
>
> | Code | Description |
> | - | - |
> | `ASTROLOGY_REPORTS_VIEW_ONLY` | Astrology reports that the buyer reads online. This code does not include a live session with an astrologer. |
> | `BOOKS_DIGITAL_ACCESS` | A digital book that the buyer reads online and does not download. |
> | `BOOKS_DIGITAL_DOWNLOAD` | A digital book that the buyer downloads to a device. |
> | `DIGITAL_ACCESS_ART_VIDEO` | Streamed video works, such as movies and TV shows. |
> | `DIGITAL_ACCESS_AUDIO_ONLY` | Streamed audio works, such as songs. |
> | `DIGITAL_AUDIO_NONPERMANENT_USE_RIGHTS_DOWNLOAD` | A downloaded audio file that the buyer can use for a limited time. |
> | `DIGITAL_AUDIO_PERMANENT_USE_RIGHTS_DOWNLOAD` | A downloaded audio file that the buyer can use permanently. |
> | `DIGITAL_AUDIO_STREAMED` | A streamed audio file. |
> | `DIGITAL_AUDIO_STREAMED_LIVE` | Live streamed audio. |
> | `DIGITAL_DOWNLOAD_ART_VIDEO` | Downloaded video works, such as movies and TV shows. |
> | `DIGITAL_DOWNLOAD_AUDIO_ONLY` | Downloaded audio works, such as songs. |
> | `DIGITAL_GRAPHICS_DOWNLOAD` | A downloaded graphics file. |
> | `DIGITAL_IMAGES_DOWNLOAD` | A downloaded image file. |
> | `DIGITAL_VIDEO_STREAMED` | A streamed video. |
> | `DIGITAL_VIDEO_STREAMED_LIVE` | Live streamed video. |

> [accordion] Software and SaaS (32)
>
> Use these codes for software, and for support and updates that you sell with software. Some codes depend on the location of the server.
>
> | Code | Description |
> | - | - |
> | `BUNDLED_PROGRAMMING_IMPLEMENTATION_SAAS` | Setup and programming work that is part of the price of online software. |
> | `CONFERENCING_SAAS_DOWNLOADABLE_COMPONENT` | Online conferencing software that includes a part the buyer downloads. |
> | `CONFERENCING_SAAS_NO_MS_SERVER` | Online conferencing software with no server in Mississippi. |
> | `CONFERENCING_SAAS_WITH_MS_SERVER` | Online conferencing software with a server in Mississippi. |
> | `CUSTOM_PROGRAMMING` | Computer programming that the seller does for one buyer. |
> | `CUSTOM_SOFTWARE` | Software that the seller makes for one customer. |
> | `DATA_PROCESSING` | Processing or conversion of data that the buyer supplies. |
> | `GENERAL_SAAS_NO_MS_SERVER` | Online software with no server in Mississippi. |
> | `GENERAL_SAAS_WITH_MS_SERVER` | Online software with a server in Mississippi. |
> | `INFRA_SERVICE_COMPUTE_MEMORY` | Online servers that the buyer rents by CPU and memory use. The buyer does not control the hardware. If a state has no rule for this service, the tax rules treat it as a rental of computer equipment. |
> | `INFRA_SERVICE_DATA_STORAGE` | Online storage and backup that the buyer rents by use. The buyer does not control the hardware. If a state has no rule for this service, the tax rules treat it as a data storage service. |
> | `OPTIONAL_SAAS_HELPDESK_SUPPLIER` | Optional help desk support for online software, with no updates. |
> | `OPTIONAL_SAAS_UPDATES_SUPPLIER_NO_MS_SERVER` | An optional maintenance plan with regular updates for online software. The software does not run on a server in Mississippi. |
> | `OPTIONAL_SAAS_UPDATES_SUPPLIER_WITH_MS_SERVER` | An optional maintenance plan with regular updates for online software. The software runs on a server in Mississippi. |
> | `REQUIRED_SAAS_HELPDESK_SUPPLIER` | Required help desk support for online software, with no updates. |
> | `REQUIRED_SAAS_UPDATES_SUPPLIER_NO_MS_SERVER` | A required maintenance plan with regular updates for online software. The software does not run on a server in Mississippi. |
> | `REQUIRED_SAAS_UPDATES_SUPPLIER_WITH_MS_SERVER` | A required maintenance plan with regular updates for online software. The software runs on a server in Mississippi. |
> | `SAAS_GENERAL` | Online software that the buyer uses without a download. The tax rules for this code assume that the server is in the same state as the buyer. |
> | `SAAS_GENERAL_B2B` | Online software that a business buys. |
> | `SAAS_WITH_DATABASE_ACCESS` | Online software that gives access to a database that the seller collects. |
> | `SAAS_WITH_DOWNLOAD_UNUSED` | Online software that includes a download, such as an app. The buyer does not use the download. |
> | `SAAS_WITH_DOWNLOAD_USED` | Online software that includes a download, such as an app. The buyer uses the download to get access. |
> | `SECURITY_SAAS_DOWNLOADABLE_COMPONENT` | Online security software that includes a part the buyer downloads. |
> | `SECURITY_SAAS_NO_MS_SERVER` | Online security software with no server in Mississippi. |
> | `SECURITY_SAAS_WITH_MS_SERVER` | Online security software with a server in Mississippi. |
> | `SEPARATE_STATED_PROGRAMMING_IMPLEMENTATION_SAAS` | Optional setup and programming work for online software, as a separate line on the invoice. |
> | `SOFTWARE_B2B` | Ready-made software that a business uses. The seller does not change it for the buyer. |
> | `SOFTWARE_B2B_LICENSE` | A time-limited license for ready-made software that a business uses. The buyer gets it electronically. The seller does not change it. |
> | `SOFTWARE_DOWNLOAD` | Ready-made software that a person uses. The seller does not change it for the buyer. |
> | `SOFTWARE_NON_ENTERTAINMENT` | Software that a person uses for a purpose other than entertainment. This code does not include software for a business. |
> | `SOFTWARE_PERSONAL` | A time-limited license for ready-made software that a person uses. The buyer gets it electronically. The seller does not change it. |
> | `WEBSITE_HOSTING` | Website hosting. |

> [accordion] Video games and gift cards (4)
>
> Use these codes for game subscriptions, in-game currency and gift cards.
>
> | Code | Description |
> | - | - |
> | `GIFT_CARDS` | A gift card that the buyer can use to buy products or services. This code does not include codes that unlock digital goods. |
> | `VIDEOGAME_IN_GAME_CURRENCY_GENERAL` | Currency for a video game. The buyer can use it for game time. |
> | `VIDEOGAME_SUBSCRIPTION_GENERAL` | A subscription to a video game that the buyer downloads to a computer. |
> | `VIDEOGAME_SUBSCRIPTION_ONLINE_ONLY` | A subscription to a video game that the buyer plays online with no download. |

> [accordion] Coaching, services and events (22)
>
> Use these codes for work that a person does, and for entry to events.
>
> | Code | Description |
> | - | - |
> | `ASSEMBLY_SEPARATELY_STATED_LABOR` | Labor to assemble physical goods, as a separate line on the invoice. |
> | `ASTROLOGY_SERVICES` | An online astrology session with a real person by video call. |
> | `CONSULTING_SERVICES_BUSINESS` | Professional consulting for businesses. |
> | `CONSULTING_SERVICES_GENERAL` | Consulting that no other code in this group includes. |
> | `CONSULTING_SERVICES_PERSONAL` | Consulting about the buyer's personal life. |
> | `EMBROIDARY_AND_ENGRAVING` | An embroidery and engraving service. |
> | `EMBROIDERY_CLOTHING` | An embroidery service on clothing. |
> | `EVENT_TICKETS` | A ticket to an entertainment event. |
> | `EV_CHARGING` | Electric vehicle charging. Use this code only in Utah. |
> | `INSURANCE_SHORT_TERM_RENTAL_OPTIONAL` | Optional insurance for a short-term rental. |
> | `PHOTOGRAPHY_SERVICES_DIGITAL_GENERAL` | Photography that the buyer gets as digital files. |
> | `REPAIR_LUMP_SUM` | A repair with one charge for the parts and the labor. |
> | `REPAIR_SEPARATELY_STATED_LABOR` | Labor to repair physical goods, as a separate line on the invoice. |
> | `SERVICES_GENERAL` | Services that no other code in this group includes. |
> | `SERVICES_RUG_CLEAN` | A rug cleaning service. |
> | `SERVICES_TRAVEL_AGENT` | A travel agent service. |
> | `SERVICES_TRAVEL_BOOKING` | A service that books travel. |
> | `SHORT_TERM_RENTAL` | A short-term rental of physical goods. |
> | `SOCIAL_EVENT_IN_PERSON` | A social event in person. |
> | `SOCIAL_EVENT_IN_PERSON_BUSINESS` | A business or networking event in person. |
> | `WEBSITE_DEVELOPMENT` | Work to build a website. |
> | `WEB_BASED_SEMINAR` | A live online seminar about business topics, not entertainment. Attendees can ask the presenter questions. The seller does not record the seminar. The buyer cannot download or keep it. It gives no credential or academic credit. |

> [accordion] Fees, shipping, warranties and tax-free sales (15)
>
> Use these codes for charges that come with a sale, and for sales that have no tax.
>
> | Code | Description |
> | - | - |
> | `ADD_ON_FEES` | A fee that you add to the price of the main product or service. |
> | `COMPUTER_WARRANTY` | An optional warranty sold with a computer. |
> | `CREDIT_CARD_FEE` | A fee to pay by credit card for physical goods. |
> | `EXEMPT` | A product that has no tax. |
> | `HANDLING` | A handling charge, as a separate line on the invoice. |
> | `INSTALLATION` | An installation charge, as a separate line on the invoice. |
> | `MARKETING_FEES` | Fees for online marketing. |
> | `NON_TAXABLE` | Products and services that have no sales tax. |
> | `OPTIONAL_WARRANTY` | An optional warranty that the seller sells with physical goods. |
> | `PAYMENT_PROCESSING_SERVICES` | Payment processing. |
> | `PRODUCT_INSURANCE` | Shipping insurance. It pays the buyer if someone steals the package after delivery. |
> | `REFERRAL_COMMISSIONS` | A commission for marketing referrals. |
> | `SHIPPING` | A shipping charge. |
> | `SHIPPING_ACTUAL_COST` | A shipping charge that passes the seller's exact cost to the buyer. |
> | `SHIPPING_OPTIONAL_FOBORIGIN_ATCOST` | An optional shipping charge at the seller's exact cost, as a separate line on the invoice. The buyer owns the goods when they leave the seller's shipping point. The buyer takes the risk of loss from that point. |

> [accordion] General goods, home and garden (45)
>
> Use these codes for physical items that no other group includes.
>
> | Code | Description |
> | - | - |
> | `BICYCLE_HELMET` | A bicycle helmet. |
> | `BOOKS` | A printed book. |
> | `BOOKS_REFERENCE` | A printed reference book, such as a dictionary, encyclopedia or technical guide. |
> | `BOOKS_SHEET_MUSIC` | Printed sheet music. |
> | `BOOKS_TEXTBOOK` | A printed textbook for a class. |
> | `ENERGY_STAR_APPLIANCE_COMMERCIAL` | An ENERGY STAR product sold to a business. |
> | `ENERGY_STAR_APPLIANCE_LIST_A_COMMERCIAL` | An ENERGY STAR product on Texas list A, sold to a business. |
> | `ENERGY_STAR_APPLIANCE_LIST_A_PERSONAL` | An ENERGY STAR product on Texas list A, sold to a person. |
> | `ENERGY_STAR_APPLIANCE_LIST_B_PERSONAL` | An ENERGY STAR product on Texas list B, sold to a person. |
> | `FIRE_EXTINGUISHER` | A fire extinguisher. |
> | `FISHING_WADERS` | Fishing waders. Most clothing tax exemptions do not include them. |
> | `GENERAL_MERCHANDISE` | Physical goods that no other code in this group includes. |
> | `HOME_AXE` | An axe. |
> | `HOME_BED_BATH` | Bed and bath items, such as mats, rugs, shower curtains, towels, sheets, blankets, mattress pads and pillows. Use this code for the South Carolina sales tax holiday on these items. No other tax exemption applies to these items. |
> | `HOME_BICYCLES` | A bicycle or electric bicycle. |
> | `HOME_CHAINSAW` | A chainsaw. |
> | `HOME_CHAINSAW_ACCESSORY` | A chainsaw accessory. This code includes only chains, bars, nose lubricants, sharpeners, files, wrenches, cases, scabbards and repair parts. |
> | `HOME_CHAINSAW_GASOLINE` | Two-cycle fuel for a chainsaw. |
> | `HOME_CHAINSAW_SAFETY_APPAREL` | Safety items to wear with a chainsaw, such as chaps, gloves, hearing protection, helmets and safety glasses. |
> | `HOME_CHARCOAL` | Charcoal for cooking. |
> | `HOME_PAPER_GOODS` | Other disposable paper products for the home. |
> | `HOME_PAPER_PLATES_CUPS` | Paper plates and cups. |
> | `HOME_PAPER_TOWELS` | Paper towels, paper napkins and facial tissues. |
> | `HOME_PLASTIC_PLATES_CUPS` | Disposable plastic plates and cups. |
> | `HOME_SHOEPOLISH` | Polish for shoes. |
> | `LIFE_JACKET` | A life jacket. |
> | `LUBRICATING_OIL` | Lubricating oil, such as motor oil and hydraulic fluid. |
> | `NEWSPAPER` | A daily printed newspaper. |
> | `PAPER_BAG` | A fee for a paper bag. Use this code to record bag fees, not to calculate tax. |
> | `PHOTO_BOOKS` | Photo books. |
> | `PICTURES_PRINTED` | Printed pictures. |
> | `PLANT_FOOD_ANNUAL` | Plants that grow food for one year. |
> | `PLANT_FOOD_PERENNIAL` | Plants that grow food for more than one year. |
> | `PLANT_NON_FOOD` | Plants that do not grow food. |
> | `PLANT_SEEDS_FOOD` | Seeds for plants that grow food. |
> | `PLANT_SEEDS_NON_FOOD` | Seeds for plants that do not grow food. |
> | `PLASTIC_BAG` | A fee for a plastic bag. Use this code to record bag fees, not to calculate tax. |
> | `SOLAR_ENERGY_GENERATION_COMPONENTS_COMMERCIAL` | Solar panels, racks, mounts and similar parts for a commercial building. This code does not include parts for power plants. |
> | `SOLAR_ENERGY_GENERATION_COMPONENTS_RESIDENTIAL` | Solar panels, racks, mounts and similar parts for a home. This code does not include parts for power plants. |
> | `SPORTS_EQUIPMENT_GENERAL` | Sports equipment that no other code in this group includes. |
> | `TARPS` | Tarps. |
> | `WATER_CONSERVING_PRODUCTS` | Products that use less water. |
> | `WATER_SENSE_PRODUCTS_COMMERCIAL` | A WaterSense product sold to a business. |
> | `WATER_SENSE_PRODUCTS_PERSONAL` | A WaterSense product sold to a person. |
> | `WETSUITS_AND_DRYSUITS` | Wetsuits and dry suits. Most clothing tax exemptions do not include them. |

> [accordion] Computers, phones and electronics (12)
>
> Use these codes for computers, phones, printers and the supplies that you sell with them.
>
> | Code | Description |
> | - | - |
> | `COMPUTER_EREADER` | An electronic book reader that shows only electronic books. |
> | `COMPUTER_EREADER_WORD_PROCESSING` | An electronic book reader or computer that can also do word processing. |
> | `COMPUTER_LAPTOP` | A laptop computer. |
> | `COMPUTER_PERIPHERAL` | A device that connects to a computer, such as a mouse, keyboard, camera, speaker or scanner. |
> | `COMPUTER_PRINTER` | A computer printer. |
> | `COMPUTER_PRINTER_PAPER` | Printer paper. |
> | `COMPUTER_PRINTER_SUPPLIES` | Printer supplies, such as toner and ink cartridges. |
> | `COMPUTER_STORAGE_MEDIA` | Portable storage for a computer, such as a disk or a memory card. |
> | `COMPUTER_TABLET` | A tablet computer. |
> | `HOME_CELL_PHONE` | A cell phone sold without a wireless plan or card. |
> | `HOME_CELL_PHONE_CHARGER` | A cell phone charger. |
> | `HOME_ELECTRONIC_DEVICE` | A cell phone or similar electronic device that a student uses for a course. Use this code only when no other code applies. |

> [accordion] Camping, fishing and hunting (14)
>
> Use these codes for outdoor gear. Some states have special tax rules for hunting and fishing supplies.
>
> | Code | Description |
> | - | - |
> | `OUTDOOR_ARCHERY_EQUIPMENT` | Archery equipment. |
> | `OUTDOOR_CAMPING_CHAIR` | A camping chair. |
> | `OUTDOOR_CAMPING_FLASHLIGHT_LANTERN` | A flashlight or lantern for camping. |
> | `OUTDOOR_CAMPING_STOVE_SLEEPING` | Camping gear for cooking or sleeping. |
> | `OUTDOOR_CAMPING_SUPPLIES_GENERAL` | Camping supplies that no other code in this group includes. |
> | `OUTDOOR_CAMPING_TENT` | A camping tent. |
> | `OUTDOOR_FISHING_BAIT` | Fishing bait. |
> | `OUTDOOR_FISHING_ROD_REEL_COMBO` | A fishing rod and reel sold together for one price. |
> | `OUTDOOR_FISHING_ROD_REEL_SEPARATE` | A fishing reel sold without a rod. |
> | `OUTDOOR_FISHING_SUPPLIES_GENERAL` | A fishing rod sold without a reel. |
> | `OUTDOOR_FISHING_TACKLE_BOX` | A fishing tackle box. |
> | `OUTDOOR_HUNTING_ACCESSORY` | A hunting accessory, such as a stand, blind, decoy, animal bait or pirogue. |
> | `OUTDOOR_HUNTING_KNIFE` | A hunting knife. |
> | `OUTDOOR_HUNTING_SUPPLIES_GENERAL` | Hunting supplies that no other code in this group includes. |

> [accordion] School supplies (8)
>
> Use these codes for items that students use. Some states do not tax these items during a back-to-school sales tax holiday.
>
> | Code | Description |
> | - | - |
> | `SCHOOL_BACKPACK` | A backpack for a student. |
> | `SCHOOL_CALCULATOR_BASIC` | A basic calculator. |
> | `SCHOOL_CALCULATOR_GRAPHING` | A graphing calculator. |
> | `SCHOOL_GLOBE` | A globe for teaching in a school. |
> | `SCHOOL_LEARNING_AID` | Learning aids and puzzles. |
> | `SCHOOL_LUNCH_BOX` | A lunch box. |
> | `SCHOOL_MAP` | A map for a student. |
> | `SCHOOL_MUSICAL_INSTRUMENT` | A musical instrument. |

> [accordion] Storm and emergency supplies (20)
>
> Use these codes for items that people buy to prepare for storms and other emergencies. Some states do not tax these items during a sales tax holiday.
>
> | Code | Description |
> | - | - |
> | `HOME_ARTIFICIAL_ICE` | Artificial ice. |
> | `HOME_BATTERY` | An AAA, AA, C, D, 6-volt or 9-volt battery. This code does not include lithium-ion batteries, vehicle batteries or other batteries. |
> | `HOME_COOLER` | A cooler. |
> | `HOME_DUCT_TAPE` | Duct tape. |
> | `HOME_EMERGENCY_LADDER` | An emergency ladder. |
> | `HOME_FLASHLIGHT` | A flashlight. |
> | `HOME_FUEL_TANK` | A tank for gasoline or diesel fuel. |
> | `HOME_GENERATOR_PORTABLE` | A portable power generator for a home. |
> | `HOME_HARDENING_PRODUCT` | Products that make a home stronger before a hurricane or other severe weather. |
> | `HOME_HURRICANE_PREP` | Supplies to prepare for a hurricane. |
> | `HOME_HURRICANE_SHUTTERS` | Hurricane shutters. |
> | `HOME_INVERTER` | An inverter for a generator. |
> | `HOME_MANUAL_CAN_OPENER` | A manual can opener. |
> | `HOME_PHOTOVOLTAIC_DEVICE` | A solar device that makes electricity. |
> | `HOME_POWER_CORD` | A power cord for a generator. |
> | `HOME_SELF_POWERED_LIGHT` | A light with its own power for severe weather, such as a flashlight, lantern or glow stick. |
> | `HOME_SMOKE_CO_DETECTOR` | A smoke detector or carbon monoxide detector. |
> | `HOME_STORM_WINDOW_PROTECTION` | Products that protect windows during severe weather. |
> | `HOME_TIE_DOWN_KIT` | A tie-down kit for a home. |
> | `HOME_WEATHER_RADIO` | A weather radio. |

> [accordion] Clothing and accessories (52)
>
> Use these codes for clothing, costumes and jewelry.
>
> | Code | Description |
> | - | - |
> | `CLOTHING_ARM_LEG_WARMERS` | Arm and leg warmers. |
> | `CLOTHING_ATHLETIC` | Special clothing for sports, such as batting helmets and cleats. |
> | `CLOTHING_ATHLETIC_SHOES` | Special shoes for a sport, such as cleats, dance shoes, bowling shoes, bike shoes or turf shoes. This code does not include ski boots. |
> | `CLOTHING_ATHLETIC_SUPPORTER` | An athletic supporter, such as a cup. |
> | `CLOTHING_BACKPACK_GENERAL` | A backpack for general use. |
> | `CLOTHING_BACKPACK_HIKING` | A special backpack for hiking or camping. |
> | `CLOTHING_BANDANAS` | A bandana. |
> | `CLOTHING_BATHING_SUITS` | A bathing suit. |
> | `CLOTHING_BELTBUCKLES` | Belt buckles. |
> | `CLOTHING_BOOTS_ATHLETIC` | Special boots for a sport, such as climbing or dirt biking. This code does not include ski boots or fishing waders. |
> | `CLOTHING_BOOTS_SKI` | Ski boots. |
> | `CLOTHING_BRIEFCASES` | A briefcase. |
> | `CLOTHING_CHILD_UNDER_11` | Clothing with a label or size for children younger than 11. |
> | `CLOTHING_CHILD_UNDER_14` | Clothing with a label or size for children younger than 14. |
> | `CLOTHING_COSTUMES` | Costumes for adults. |
> | `CLOTHING_DIAPERS` | Cloth diapers. |
> | `CLOTHING_FABRIC_YARN` | Fabric and yarn to make clothing. |
> | `CLOTHING_FANNY_TOTE_DIAPER_BAGS` | A fanny pack, tote bag or diaper bag. |
> | `CLOTHING_FORMAL` | Formal clothing, such as tuxedos and formal dresses. This code does not include jewelry or other accessories. |
> | `CLOTHING_GENERAL` | Everyday clothing, such as shirts, pants and socks. |
> | `CLOTHING_GLOVES_ATHLETIC` | Special gloves for a sport. This code does not include golf gloves or baseball gloves. |
> | `CLOTHING_GLOVES_GOLF_BASEBALL` | Special gloves for golf or baseball. |
> | `CLOTHING_GLOVES_LEATHER` | Leather gloves. |
> | `CLOTHING_GLOVES_MEDICAL` | Medical gloves for general use, such as latex gloves. |
> | `CLOTHING_GLOVES_RUBBER` | Rubber gloves. |
> | `CLOTHING_GLOVES_WORK` | Gloves for gardening or work. |
> | `CLOTHING_HAIR_NOTIONS` | Small hair items, such as barrettes and hair ties. |
> | `CLOTHING_HANDBAGS` | Handbags and purses. |
> | `CLOTHING_HANDKERCHIEFS` | Handkerchiefs. |
> | `CLOTHING_HEADBANDS` | Headbands. |
> | `CLOTHING_INSOLES` | Insoles for shoes, sold without the shoes. |
> | `CLOTHING_JEWELRY` | Jewelry. |
> | `CLOTHING_MATERNITY` | Maternity clothing. |
> | `CLOTHING_NOTIONS` | Sewing items, such as buttons, snaps and other fasteners. |
> | `CLOTHING_RENTAL` | A rental of clothing for general use. |
> | `CLOTHING_SAFETY` | Safety clothing and shoes, such as steel-toe boots and reflective vests. |
> | `CLOTHING_SCARVES` | Scarves. |
> | `CLOTHING_SCHOOL_UNIFORMS` | School uniforms. |
> | `CLOTHING_SCHOOL_UNIFORM_SHOES` | Shoes for a school uniform. |
> | `CLOTHING_SHOE_LACES` | Shoe laces, sold without the shoes. |
> | `CLOTHING_SUNGLASSES` | Sunglasses with no prescription. |
> | `CLOTHING_TODDLER` | Clothing for toddlers. |
> | `CLOTHING_UMBRELLAS` | Umbrellas. |
> | `CLOTHING_UNIFORMS` | Sports uniforms. |
> | `CLOTHING_UNIFORM_ATHLETIC` | A uniform for a sports competition, such as a baseball or football uniform. |
> | `CLOTHING_UNIFORM_OTHER` | A uniform for work, or for a recreational or social organization. |
> | `CLOTHING_WALLETS` | Wallets. |
> | `CLOTHING_WATCHES` | Watches. |
> | `CLOTHING_WIGS_HAIRPIECES` | Wigs and hairpieces. |
> | `CLOTHING_YOUTH_UNDER_15` | Clothing with a label or size for children under 15. |
> | `OUTDOOR_HUNTING_CLOTHING_GENERAL` | Clothing for hunting that no other code in this group includes. |
> | `OUTDOOR_HUNTING_SPECIALTY_APPAREL` | Special items to wear while hunting, such as a bandolier, holster, belt or sling. |

> [accordion] Food and pet food (24)
>
> Use these codes for food that people eat, and for pet food.
>
> | Code | Description |
> | - | - |
> | `FOOD_BAKERYPRODUCT` | A single baked item that the seller did not bake. |
> | `FOOD_BUNDLE` | A gift package of candy and other items, such as a basket. The other items are more than half of the value. |
> | `FOOD_BUNDLE_MOSTLY_FOOD` | A gift package of candy and other items, such as a basket. The candy is more than half of the value. |
> | `FOOD_BUNDLE_MOSTLY_NON_FOOD` | A gift package of candy and other items, such as a basket. The other items are more than half of the value. |
> | `FOOD_CANDY` | Candy bars, drops or pieces with no flour. It is candy under the Streamlined Sales and Use Tax Agreement. |
> | `FOOD_CANDYFORBAKING` | Sweet products for baking, such as chocolate chips, sprinkles and sweetened baking chocolate. For unsweetened chocolate, use `FOOD_GENERAL`. |
> | `FOOD_CANDY_COATED` | Food with a candy coating, such as coated pretzels, cookies or cereal bars. |
> | `FOOD_CANDY_WITH_FLOUR` | Candy that contains flour and is not a bar, drop or piece. It is not candy under the Streamlined Sales and Use Tax Agreement. |
> | `FOOD_FOODCOLORING` | Food colors and dyes. |
> | `FOOD_FRUIT_SNACKS` | Fruit snacks with fruit as the first ingredient. |
> | `FOOD_GENERAL` | Grocery food for home use, such as bread and cheese. This code does not include prepared food. |
> | `FOOD_ICECREAM` | A package of several ice cream servings. It is larger than a single serving. In states with a size limit, the tax rules assume that the package is larger than the limit. |
> | `FOOD_ICECREAMSINGLESERVE` | Ice cream in a package with a single-serving label. In states with a size limit, the tax rules assume that the package is smaller than the limit. |
> | `FOOD_MARSHMALLOWS` | Marshmallows. |
> | `FOOD_NUTRITION_BAR_CONTAINS_FLOUR` | A nutrition or energy bar that contains flour and has a nutrition facts label. |
> | `FOOD_NUTRITION_BAR_NO_FLOUR` | A nutrition or energy bar with no flour and a nutrition facts label. |
> | `FOOD_NUTRITION_BAR_NO_SWEETENERS` | A nutrition or energy bar with no sweetener and no candy. |
> | `FOOD_PREPAREDFOODS` | A fresh sandwich that the seller makes. |
> | `FOOD_ROASTED_NUTS` | Honey roasted nuts. |
> | `FOOD_SNACKS` | A snack with a single-serving label or less than 2.5 ounces. |
> | `FOOD_SOLDTOBUSINESS` | Grocery food that the seller sends to a business. |
> | `FOOD_SWEETENED_DRIED_FRUIT` | Sweetened dried fruit. |
> | `FOOD_TRAIL_MIX` | Trail mix that contains candy and no flour. |
> | `PET_FOOD` | Food for pets, such as dogs, cats, rabbits and birds. |

> [accordion] Drinks (46)
>
> Use these codes for drinks without alcohol. Many juice codes depend on the percentage of real juice. The tax rules treat all juice drinks as sweetened, because juice contains natural sugar.
>
> | Code | Description |
> | - | - |
> | `100_PERCENT_COFFEE` | Pure coffee in a sealed container from the factory. It has no sweetener and no milk. |
> | `100_PERCENT_TEA` | Pure tea in a sealed container from the factory. It has no sweetener and no milk. |
> | `BEVERAGES` | A soft drink in a sealed container from the factory. |
> | `BEVERAGE_BOTTLED_WATER` | Bottled water in a sealed container from the factory. It is not carbonated and has no flavor or sweetener. |
> | `BEVERAGE_CARBONATED` | A carbonated soft drink in a sealed container from the factory. |
> | `BEVERAGE_CARBONATED_JUICE_0_25_PERCENT` | A carbonated juice drink with less than 25% juice on the label. |
> | `BEVERAGE_CARBONATED_JUICE_100_PERCENT` | A carbonated juice drink with 100% juice on the label. |
> | `BEVERAGE_CARBONATED_JUICE_25_50_PERCENT` | A carbonated juice drink with 25% to less than 50% juice on the label. |
> | `BEVERAGE_CARBONATED_JUICE_50_70_PERCENT` | A carbonated juice drink with 50% to less than 70% juice on the label. |
> | `BEVERAGE_CARBONATED_JUICE_70_100_PERCENT` | A carbonated juice drink with 70% to less than 100% juice on the label. |
> | `BEVERAGE_CARBONATED_MINERAL_WATER` | Carbonated mineral water in a sealed container from the factory. |
> | `BEVERAGE_CARBONATED_NA_BEER_WINE` | Carbonated, sweetened beer or wine with less than 0.05% alcohol. |
> | `BEVERAGE_CARBONATED_WATER` | Carbonated water with no flavor or sweetener, in a sealed container from the factory. |
> | `BEVERAGE_CARBONATED_WATER_SWEETENED` | Sweetened carbonated water in a sealed container from the factory. |
> | `BEVERAGE_CARBONATED_WATER_UNSWEETENED` | Flavored carbonated water with no sweetener, in a sealed container from the factory. |
> | `BEVERAGE_COFFEE_TEA` | Pure coffee or tea in a sealed container from the factory. It has no sweetener and no milk. |
> | `BEVERAGE_DISTILLED_WATER` | Distilled water in a sealed container from the factory. It is not carbonated and has no flavor or sweetener. |
> | `BEVERAGE_FLAVORED_UNSWEETENED_WATER` | Flavored water with no sweetener, in a sealed bottle. |
> | `BEVERAGE_FRUIT_JUICE_0_10_PERCENT` | A fruit juice drink, not carbonated, with less than 10% juice. |
> | `BEVERAGE_FRUIT_JUICE_100_PERCENT` | Fruit juice, not carbonated, with 100% juice. |
> | `BEVERAGE_FRUIT_JUICE_10_25_PERCENT` | A fruit juice drink, not carbonated, with 10% to less than 25% juice. |
> | `BEVERAGE_FRUIT_JUICE_25_50_PERCENT` | A fruit juice drink, not carbonated, with 25% to 50% juice. |
> | `BEVERAGE_FRUIT_JUICE_50_70_PERCENT` | A fruit juice drink, not carbonated, with more than 50% to less than 70% juice. |
> | `BEVERAGE_FRUIT_JUICE_70_100_PERCENT` | A fruit juice drink, not carbonated, with 70% to less than 100% juice. |
> | `BEVERAGE_ICE_COFFEE` | Iced coffee in a sealed container from the factory. It has no sweetener and no milk. |
> | `BEVERAGE_JUICE` | A fruit juice drink, not carbonated, with more than 50% to less than 70% juice. |
> | `BEVERAGE_JUICE_CONCENTRATE_0_25_PERCENT` | Juice concentrate with less than 25% juice. |
> | `BEVERAGE_JUICE_CONCENTRATE_100_PERCENT` | Juice concentrate with 100% juice. |
> | `BEVERAGE_JUICE_CONCENTRATE_25_50_PERCENT` | Juice concentrate with 25% to 50% juice. |
> | `BEVERAGE_JUICE_CONCENTRATE_50_70_PERCENT` | Juice concentrate with 50% to 70% juice. |
> | `BEVERAGE_JUICE_CONCENTRATE_70_100_PERCENT` | Juice concentrate with 70% to less than 100% juice. |
> | `BEVERAGE_MILK` | Milk. |
> | `BEVERAGE_MINERAL_WATER` | Mineral water in a sealed container from the factory. It is not carbonated and has no flavor or sweetener. |
> | `BEVERAGE_MIXES` | A powder that the buyer mixes with water to make a soft drink. |
> | `BEVERAGE_POWDER_MIXED_WITH_MILK` | A drink powder that the buyer mixes with milk, such as chocolate milk powder. |
> | `BEVERAGE_SOFT_DRINK` | A soft drink in a sealed container from the factory. |
> | `BEVERAGE_SOFT_DRINK_MIX` | A liquid that the buyer mixes with water to make a soft drink. |
> | `BEVERAGE_SWEET_TEA` | Sweetened tea with no milk, in a sealed container from the factory. |
> | `BEVERAGE_SWEET_TEA_MIX` | A sweetened tea mix that the buyer mixes with water. |
> | `BEVERAGE_UNSWEETENED_TEA` | Tea with no sweetener and no milk, in a sealed container from the factory. |
> | `BEVERAGE_VEGETABLE_JUICE_0_10_PERCENT` | A vegetable juice drink, not carbonated, with less than 10% juice. |
> | `BEVERAGE_VEGETABLE_JUICE_100_PERCENT` | Vegetable juice, not carbonated, with 100% juice. |
> | `BEVERAGE_VEGETABLE_JUICE_10_25_PERCENT` | A vegetable juice drink, not carbonated, with 10% to less than 25% juice. |
> | `BEVERAGE_VEGETABLE_JUICE_25_50_PERCENT` | A vegetable juice drink, not carbonated, with 25% to 50% juice. |
> | `BEVERAGE_VEGETABLE_JUICE_50_70_PERCENT` | A vegetable juice drink, not carbonated, with more than 50% to less than 70% juice. |
> | `BEVERAGE_VEGETABLE_JUICE_70_100_PERCENT` | A vegetable juice drink, not carbonated, with 70% to less than 100% juice. |

> [accordion] Health and personal care (54)
>
> Use these codes for medicine, supplements and personal care items.
>
> | Code | Description |
> | - | - |
> | `FIRST_AID_KIT` | A first aid kit with bandages, tape and over-the-counter drugs. The drugs are less than half of the kit's value. |
> | `HOME_ACNETREATMENT` | An acne treatment with an over-the-counter drug label. |
> | `HOME_ACNE_CLEANSER_NONMED` | An acne cleanser with no medicine. |
> | `HOME_ACNE_OTC_CREAM` | An acne cream with an over-the-counter drug label. The buyer does not eat it. |
> | `HOME_ACNE_OTC_KIT_MOSTLY_TPP` | An acne kit with a treatment drug, a cleanser and a moisturizer. The drug and cleanser are more than half of the value. The drug alone is less than half of the value. |
> | `HOME_ACNE_OTC_KIT_MOSTLY_TREATMENT` | A kit with shampoo, serum and dietary supplements. The supplements are more than half of the value. |
> | `HOME_ACNE_OTC_W_ACTIVE_INGREDIENT` | An acne cleanser with an active ingredient on the label. |
> | `HOME_ADULT_DIAPERS` | Diapers for adults. |
> | `HOME_BANDAGES` | Bandages and gauze for wounds, with no medicine. |
> | `HOME_CONDOMS` | Condoms with no medicine. |
> | `HOME_CONTACTSOLUTION` | A solution to clean and wet contact lenses. The buyer does not put it in the eye. |
> | `HOME_COSMETICS` | Makeup, such as lipstick and lip gloss. |
> | `HOME_COTTON_SWABS` | Cotton swabs for single use. |
> | `HOME_DENTURECLEANERS` | A liquid or powder that cleans dentures outside the mouth. |
> | `HOME_DENTURES` | A product that holds dentures in the mouth. |
> | `HOME_DEODORANT_ANTIPERSPIRANT` | Deodorant and antiperspirant. |
> | `HOME_EYEGLASSES_CONTACTS` | Reading glasses that the buyer gets without a prescription. An eye doctor does not sell them. |
> | `HOME_FACE_MASK` | A reusable face mask for an adult. This code does not include masks for warmth. |
> | `HOME_FACE_MASK_SINGLE_USE` | Disposable face masks for single use. |
> | `HOME_FEMININEHYGIENE` | Feminine hygiene products with no medicine and no medical claim, such as sprays. This code does not include products for menstruation. |
> | `HOME_FLOSS` | Dental floss. |
> | `HOME_HAIR_LOSS_OTC` | A hair loss treatment with an over-the-counter drug label. |
> | `HOME_HAND_SANITIZER` | Hand sanitizer with an over-the-counter drug label. |
> | `HOME_INCONTINENCE_PRODUCTS` | Incontinence products other than diapers, liners or underwear. |
> | `HOME_INSECT_REPELLENT` | Insect repellent. |
> | `HOME_LIPBALM_MED` | Lip balm with medicine. |
> | `HOME_LIPBALM_NONMED` | Lip balm with no medicine. |
> | `HOME_MEDICALBRACES` | Braces and supports that the buyer wears on the body. This code does not include elastic braces. |
> | `HOME_MEDICAL_CUSTOM_PRESCRIBED_FOOT_ORTHOTIC` | A foot orthotic made for one person, such as an insole or ankle-foot orthosis. It needs a prescription. It is for a person with diabetes, or it corrects and supports the foot. Medicare or Medicaid covers it. |
> | `HOME_MEDICAL_CUSTOM_PRESCRIBED_TOE_FILLER` | A toe filler made for one person. It needs a prescription. It is for a person with diabetes, or it corrects and supports the foot. Medicare or Medicaid covers it. |
> | `HOME_MEDICAL_NONCUSTOM_PRESCRIBED_FOOT_ORTHOTIC` | A ready-made foot orthotic, such as an insole or ankle-foot orthosis. It is not made for one person. It needs a prescription. It is for a person with diabetes, or it corrects and supports the foot. Medicare or Medicaid covers it. |
> | `HOME_MOUTHWASH` | Mouthwash with no over-the-counter drug label. |
> | `HOME_MOUTHWASH_MED` | Mouthwash with medicine. |
> | `HOME_N95_MASK` | An N95 mask. |
> | `HOME_NAIL_EYELASH_ADORNMENT` | Acrylic nails, eyelash extensions and similar products. |
> | `HOME_PERFUME_COLOGNE` | Perfume or cologne. |
> | `HOME_PETROLEUMJELLY` | Petroleum jelly with a drug facts label. The label does not say it is for hygiene. |
> | `HOME_SHAMPOO` | Shampoo with no over-the-counter drug label. |
> | `HOME_SHAVING` | Shaving supplies. |
> | `HOME_SHOWERCAP` | A cap that keeps hair dry in the shower or when swimming. |
> | `HOME_SUNSCREEN` | Sunscreen with a drug facts label. In states with a minimum SPF for the tax exemption, the tax rules assume that the sunscreen meets it. |
> | `HOME_TAMPONS` | Tampons. |
> | `HOME_THERMOMETER` | A reusable thermometer for home use. |
> | `HOME_TOILET_TISSUE` | Toilet paper for home use. |
> | `HOME_TOOTHBRUSH` | A toothbrush. |
> | `HOME_TOOTHPASTE` | Toothpaste with no over-the-counter drug label. |
> | `HOME_WIPES` | Wet wipes to clean objects and surfaces, not the body. |
> | `PRESCRIPTION_MEDS` | A drug that the seller can sell only with a prescription. |
> | `SUPPLEMENTS_ENERGY_DRINK` | Energy drinks with a supplement facts label. |
> | `SUPPLEMENTS_FOOD_SUBSTITUTE_BAR` | Meal replacement bars with a nutrition facts label. |
> | `SUPPLEMENTS_FOOD_SUBSTITUTE_POWDER` | Meal replacement powder with a nutrition facts label. |
> | `SUPPLEMENTS_GENERAL` | Vitamins and minerals with a supplement facts label. |
> | `SUPPLEMENTS_OIL` | An oil supplement that the buyer eats, with a supplement facts label. |
> | `TOPICAL_SUPPLEMENT_SFP` | A dietary supplement that the buyer puts on the skin. The buyer does not eat it. |

> [accordion] Baby products (11)
>
> Use these codes for products for babies and small children.
>
> | Code | Description |
> | - | - |
> | `HOME_BABY_BOTTLES` | Baby bottles. |
> | `HOME_BABY_GENERAL` | Products to care for babies. This code does not include food, clothing, diapers, car seats, cribs, strollers or medical equipment. |
> | `HOME_BABY_LOTION` | Baby lotion with no medicine. |
> | `HOME_BABY_OIL` | Baby oil with no medicine. |
> | `HOME_BABY_PACIFIER` | A pacifier for a baby or toddler. |
> | `HOME_BABY_POWDER` | Baby powder with no medicine. |
> | `HOME_BABY_POWDER_MED` | Baby powder with an over-the-counter drug label. |
> | `HOME_BABY_WIPES` | Cleaning wipes for babies and toddlers, with no medicine. |
> | `HOME_CAR_SEATS` | A car safety seat for a baby or child. |
> | `HOME_CRIBS` | A crib for a baby or toddler. |
> | `HOME_DIAPERS_DISPOSABLE` | Disposable diapers for babies and toddlers. |

> [accordion] Alcohol, tobacco, vapes, CBD and firearms (23)
>
> Use these codes for products that have age limits or special taxes in many regions.
>
> | Code | Description |
> | - | - |
> | `ALCOHOL_BEER` | Beer, malt drinks, hard seltzer and cider with 3.2% or more alcohol by volume. |
> | `ALCOHOL_COCKTAILMIX` | A sweetened cocktail mix with no alcohol. It can contain juice. |
> | `ALCOHOL_LIQUOR` | Bottled spirits, and mixed spirit drinks in sealed cans or bottles. |
> | `ALCOHOL_WINE` | Bottled wine. |
> | `CIGARETTE_CARTON` | A carton of cigarettes. |
> | `CIGARETTE_ELECTRONIC` | An electronic cigarette without vapor liquid. |
> | `CIGARETTE_INDIVIDUAL` | Single cigarettes. |
> | `CIGARETTE_PACK` | A pack of cigarettes. |
> | `CIGARS` | Cigars. |
> | `FIREARMS_ACCESSORY` | An accessory for a firearm. |
> | `FIREARMS_AMMUNITION` | Ammunition for a firearm. |
> | `FIREARMS_ARMS_AMMO_ARCHERY_BUNDLE` | A firearm, bow, ammunition or arrows. |
> | `FIREARMS_BOW_ACCESSORY` | An accessory for a firearm or bow, such as a sight, charging handle, cleaner, release or wrist guard. |
> | `FIREARMS_BOW_CASE` | A case for a bow. |
> | `FIREARMS_GENERAL` | A firearm. |
> | `HOME_CBD_EDIBLE` | CBD that the buyer eats. |
> | `HOME_CBD_TOPICAL` | CBD that the buyer puts on the skin. |
> | `TOBACCO_CHEWING` | Chewing tobacco. |
> | `TOBACCO_CIGARETTE` | Cigarettes. |
> | `TOBACCO_ECIGARETTE` | An electronic cigarette without vapor liquid. |
> | `TOBACCO_SMOKING` | Loose tobacco in packages, for pipes or hand-rolled cigarettes. |
> | `VAPOR_NICOTINE` | Vapor liquid for an electronic cigarette, with nicotine. |
> | `VAPOR_NO_NICOTINE` | Vapor liquid for an electronic cigarette, with no nicotine. |


## Related topics

- [Tax Categories](https://docs.whop.com/api-reference/products/tax-categories.md)
- [Products API](https://docs.whop.com/api-reference/products/product.md)
- [Retrieve Product (Legacy API)](https://docs.whop.com/api-reference/legacy/products/retrieve-product.md)
