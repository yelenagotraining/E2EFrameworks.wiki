#### Create mock object
```json
const mockResponseObject = {
  "userLocationsts":[
    {"userPersonalInfoId": 1,"locationId": 42159, "name":"New Dominion Freight", "isSelected": true}
  ],
  "isThirdPartyVisibility": true,
  "isShowThirdParty": true
}
```

#### Inside the test

```JS
test('customer home page intercept location rule', async ({page, context, browser}) => {
      await page.route('**/MyCarrierAPI//api/Account/GetUserLocationRule', (route) => route.fulfill( {
      status:200,
      contentType: 'application/json',
      body: JSON.stringify(mockResponseObject)
   }));
})
```