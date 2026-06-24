# WeChat Info APIs

## Principle

Treat WeChat identity and personal data as permissioned, user-triggered, and privacy-sensitive. A Mini Program can often initiate official flows, but it cannot silently take all profile data. Always check current official API status, required privacy declarations, and base library compatibility.

## Login And Identity

- Use `wx.login` to get a temporary `code`.
- Send `code` to your server or cloud function.
- The server exchanges it with WeChat for identity such as `openid`, `unionid` when conditions are met, and session information.
- Keep `appid`, `secret`, session keys, and token exchange on the server/cloud side.
- Maintain your own app session after login; refresh it when expired.

## Avatar And Nickname

- Do not assume avatar and nickname can be read silently.
- Prefer user-triggered profile editing/collection flows:
  - Use official user profile APIs or button/input capabilities when currently supported.
  - For avatar, use supported avatar selection capability such as `button` `open-type="chooseAvatar"` where available.
  - For nickname, use supported nickname input capability where available.
- Store only what the user intentionally provides.
- Provide defaults and allow skipping. Avatar/nickname are presentation data, not reliable identity.

## Phone Number

- Use a user-tapped `button` with phone-number open capability where supported.
- Send encrypted/credential data to server/cloud for verification/decryption according to current official rules.
- Treat phone as sensitive personal information. Explain use, store minimally, and support failure/denial.

## Address

- Use `wx.chooseAddress` for a user-selected WeChat shipping address when the business flow requires it.
- Trigger from a clear user action such as checkout/address selection.
- Handle denial, no address, edited address, invalid phone, and region changes.
- Do not cache address longer than needed unless user explicitly saves it in your service.

## Location

- Use location APIs only with declared purpose and permission text.
- Common flow: `wx.getSetting` -> request/use location API -> handle fail -> offer `wx.openSetting` if appropriate.
- Use `wx.getLocation`, `wx.chooseLocation`, `wx.openLocation`, and map component according to whether you need current coordinates, user-selected place, or navigation display.
- Always handle permission denial and inaccurate location.

## Other WeChat/User Capabilities

- Invoice title: use the official invoice title selection API where the checkout flow needs it.
- Clipboard: use `wx.setClipboardData` / `wx.getClipboardData` only for explicit copy/paste actions.
- Contacts/calendar: use only from user actions and handle platform support.
- Subscription messages: request per template and per user action; never assume long-term blanket permission.
- Sharing: implement `onShareAppMessage` / `onShareTimeline` where supported. Do not depend on share success callbacks for business-critical guarantees.
- Payment: use `wx.requestPayment` with server-generated payment parameters. Signing and order authority stay server-side.
- Privacy: if using sensitive APIs, include required privacy policy/declarations and visible consent flow according to the current platform rules.

## Data Handling Checklist

- Is the data required for this feature?
- Is there a user action before requesting it?
- Is the API available on the target base library and platform?
- Is privacy policy / permission text / declaration configured?
- Is denial handled without breaking the whole app?
- Is sensitive exchange done on server/cloud?
- Is stored data minimal, revocable, and protected?

