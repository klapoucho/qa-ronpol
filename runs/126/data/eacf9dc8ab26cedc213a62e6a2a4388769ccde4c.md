# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: tests/ui-mocked/marketplace/browse.spec.ts >> Marketplace Browse >> shows an error in place of the list when the API fails
- Location: tests/ui-mocked/marketplace/browse.spec.ts:107:3

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator: locator('#browseOffers').locator('.empty-state')
Expected: "Failed to load offers"
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toHaveText" locator('#browseOffers').locator('.empty-state') with timeout 5000ms
  - waiting for locator('#browseOffers').locator('.empty-state')

```

```yaml
- navigation:
  - link "Rolnopol":
    - /url: /
  - list:
    - listitem:
      - link "Home":
        - /url: /
    - listitem:
      - link "Staff & Fields Management":
        - /url: /staff-fields-main.html
    - listitem:
      - link "Financial Tracking":
        - /url: /financial.html
    - listitem:
      - link "Marketplace":
        - /url: /marketplace.html
    - listitem:
      - link "Rolnopol Map":
        - /url: /rolnopolmap.html
    - listitem:
      - link "Alerts":
        - /url: /alerts.html
    - listitem:
      - link "Documentation":
        - /url: /docs.html
    - listitem:
      - link "API Explorer":
        - /url: /swagger.html
    - listitem:
      - link "Profile":
        - /url: /profile.html
        - text: Welcome, Yesenia_85ac71027b
      - button "Logout"
- heading "Marketplace" [level=1]
- paragraph: Buy and sell fields and animals with other farmers
- text: "0 Active 0 My Offers 0 Trades 0,00 Total Value Your Balance: 13.57 ROL"
- button "Browse Offers"
- button "My Offers"
- button "Create Offer"
- button "Transaction History"
- textbox "Filter offers by any text..."
- combobox:
  - option "All Fields" [selected]
  - option "Item Type"
  - option "Name"
  - option "Description"
  - option "Price"
- paragraph: Loading offers...
- contentinfo:
  - paragraph
  - navigation "Footer navigation":
    - link "Contact us":
      - /url: /contact.html
      - text: Contact
    - link "Backend tools and feature flags":
      - /url: /backend.html
      - text: Backend
  - text: © 2026 Rolnopol v1.126.0. build by
  - link "jaktestowac.pl":
    - /url: https://jaktestowac.pl
  - link "GitHub Rolnopol repository":
    - /url: https://github.com/jaktestowac/rolnopol
  - link "GitHub":
    - /url: https://github.com/jaktestowac
  - link "YouTube":
    - /url: https://www.youtube.com/@jaktestowac?sub_confirmation=1
  - link "LinkedIn jaktestowac.pl":
    - /url: https://www.linkedin.com/company/jaktestowac
  - link "AI_Testers":
    - /url: https://aitesters.pl
  - link "GitHub":
    - /url: https://github.com/AI-Testers-pl
  - link "YouTube":
    - /url: https://www.youtube.com/@AITesterspl?sub_confirmation=1
  - link "LinkedIn AI_Testers":
    - /url: https://www.linkedin.com/company/aitesters
  - paragraph
- alert:
  - text: ✕ Error
  - button "Close notification": ×
  - text: Failed to get marketplace offers
- alert:
  - text: ✕ Error
  - button "Close notification": ×
  - text: Failed to get marketplace offers
```

# Test source

```ts
  27  |     });
  28  |     mockMarketplace(mockApi, mockSession, offerListReply([meadow, cows]));
  29  | 
  30  |     // When the user opens the Marketplace
  31  |     await marketplacePage.open();
  32  | 
  33  |     // Then Browse shows one card per offer, each with that offer's data
  34  |     await expect(marketplacePage.browseCards).toHaveCount(2);
  35  |     await expect(marketplacePage.browseCard(meadow.id)).toShowFields({
  36  |       type: 'Field',
  37  |       price: '12.34 ROL',
  38  |       seller: 'Offered by: Mock Seller A',
  39  |       details: 'Field: Mock Meadow, Area: 2.75 ha',
  40  |       description: 'Meadow by the river',
  41  |     });
  42  |     await expect(marketplacePage.browseCard(cows.id)).toShowFields({
  43  |       type: 'Animal',
  44  |       price: '7 ROL',
  45  |       seller: 'Offered by: Mock Seller B',
  46  |       details: 'Type: cow, Amount: 5',
  47  |       description: 'Dairy cows',
  48  |     });
  49  |   });
  50  | 
  51  |   test('keeps a full page of offers on one page', async ({ mockApi, mockSession, marketplacePage }) => {
  52  |     // Given the API returns exactly as many offers as one page holds
  53  |     mockMarketplace(mockApi, mockSession, offerListReply(fieldOffers(PAGE_SIZE)));
  54  | 
  55  |     // When the user opens the Marketplace
  56  |     await marketplacePage.open();
  57  | 
  58  |     // Then Browse shows them all, and there is no second page
  59  |     await expect(marketplacePage.browseCards).toHaveCount(PAGE_SIZE);
  60  |     await expect(marketplacePage.browsePageButtons).toHaveText(['« Prev', '1', 'Next »']);
  61  |     await expect(marketplacePage.browsePrev).toBeDisabled();
  62  |     await expect(marketplacePage.browseNext).toBeDisabled();
  63  |   });
  64  | 
  65  |   test('moves the offer that does not fit to a second page', async ({
  66  |     mockApi,
  67  |     mockSession,
  68  |     marketplacePage,
  69  |   }) => {
  70  |     // Given the API returns one offer more than a page holds
  71  |     const offers = fieldOffers(PAGE_SIZE + 1);
  72  |     const lastOffer = offers.at(-1)!;
  73  |     mockMarketplace(mockApi, mockSession, offerListReply(offers));
  74  | 
  75  |     // When the user opens the Marketplace
  76  |     await marketplacePage.open();
  77  | 
  78  |     // Then page 1 shows nine offers, without the last one
  79  |     await expect(marketplacePage.browseCards).toHaveCount(PAGE_SIZE);
  80  |     await expect(marketplacePage.browseCard(lastOffer.id).root).toHaveCount(0);
  81  |     await expect(marketplacePage.browsePageButtons).toHaveText(['« Prev', '1', '2', 'Next »']);
  82  |     await expect(marketplacePage.browseCurrentPage).toHaveText('1');
  83  |     await expect(marketplacePage.browsePrev).toBeDisabled();
  84  | 
  85  |     // When the user goes to the next page
  86  |     await marketplacePage.browseNext.click();
  87  | 
  88  |     // Then page 2 shows only the last one
  89  |     await expect(marketplacePage.browseCards).toHaveCount(1);
  90  |     await expect(marketplacePage.browseCard(lastOffer.id).root).toBeVisible();
  91  |     await expect(marketplacePage.browseCurrentPage).toHaveText('2');
  92  |     await expect(marketplacePage.browseNext).toBeDisabled();
  93  |   });
  94  | 
  95  |   test('says so when there are no offers', async ({ mockApi, mockSession, marketplacePage }) => {
  96  |     // Given the API returns no offers
  97  |     mockMarketplace(mockApi, mockSession, offerListReply([]));
  98  | 
  99  |     // When the user opens the Marketplace
  100 |     await marketplacePage.open();
  101 | 
  102 |     // Then Browse says so in place of the cards
  103 |     await expect(marketplacePage.browseMessage).toHaveText('No offers available');
  104 |     await expect(marketplacePage.browseCards).toHaveCount(0);
  105 |   });
  106 | 
  107 |   test('shows an error in place of the list when the API fails', async ({
  108 |     mockApi,
  109 |     mockSession,
  110 |     marketplacePage,
  111 |   }) => {
  112 |     // Given the API fails to return the offers
  113 |     mockMarketplace(mockApi, mockSession, fail('Failed to get marketplace offers', 500));
  114 | 
  115 |     // When the user opens the Marketplace
  116 |     await marketplacePage.open();
  117 | 
  118 |     // Then the API's message appears as a toast, and the rest of the page still loads
  119 |     await expect(marketplacePage.notification('Failed to get marketplace offers').first()).toBeVisible();
  120 |     await expect(marketplacePage.balance).toHaveText(`${MOCK_BALANCE} ROL`);
  121 | 
  122 |     // and Browse shows an error in place of the list
  123 |     expectFailureBecauseOf({
  124 |       title: 'When loading the offers fails, Browse shows "Loading offers..." forever',
  125 |       file: '.qa/bugs/ghissue-15/ui-marketplace-browse--failed-load-spins-forever.md',
  126 |     });
> 127 |     await expect(marketplacePage.browseMessage).toHaveText('Failed to load offers');
      |                                                 ^ Error: expect(locator).toHaveText(expected) failed
  128 |   });
  129 | });
  130 | 
```