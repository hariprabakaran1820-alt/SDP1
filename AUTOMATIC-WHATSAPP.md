# Send the OTP and bill on WhatsApp automatically

A GitHub Pages site cannot send WhatsApp messages by itself. It needs a small server in the middle. This guide uses two free-to-start services:

- **Twilio** sends the WhatsApp messages.
- **Cloudflare Workers** runs `worker.js`, which holds your secret keys and talks to Twilio.

The website then sends the OTP when the order is placed, checks the OTP the buyer types, and sends the bill when the order is confirmed. Nobody presses a send button.

## Step 1: Twilio (WhatsApp sender)

1. Create an account at https://www.twilio.com and verify your email and phone.
2. Open **Messaging → Try it out → Send a WhatsApp message**. This is the **WhatsApp Sandbox**.
3. Note the sandbox number (for example `+14155238886`) and the join code (for example `join apple-tiger`).
4. **Every phone that should receive messages must first send that join code to the sandbox number on WhatsApp, one time.** Do this on your own phone and your teammates' phones for testing.
5. From the Twilio dashboard copy your **Account SID** and **Auth Token**.

## Step 2: Cloudflare Worker (your server)

1. Create a free account at https://dash.cloudflare.com.
2. Go to **Workers & Pages → Create → Create Worker**. Give it a name such as `farmer-market-whatsapp`, then click **Deploy**.
3. Click **Edit code**, delete everything, paste the whole content of `worker.js`, and click **Deploy**.
4. Open the Worker, then **Settings → Variables and Secrets**, and add these (type **Secret** for the first four):

| Name | Value |
|------|-------|
| `TWILIO_SID` | your Twilio Account SID |
| `TWILIO_TOKEN` | your Twilio Auth Token |
| `TWILIO_FROM` | the sandbox number, for example `+14155238886` |
| `SIGN_SECRET` | any long random text you make up (20+ characters) |
| `ALLOWED_ORIGIN` | `https://hariprabakaran1820-alt.github.io` |

5. Copy your Worker address from the top of the page. It looks like `https://farmer-market-whatsapp.YOURNAME.workers.dev`.

## Step 3: Connect the website

1. Open `index.html` (or `script.js` if you use the three-file version).
2. Near the top, find this line:

   ```js
   const API_URL = "";
   ```

3. Paste your Worker address between the quotes, with no slash at the end:

   ```js
   const API_URL = "https://farmer-market-whatsapp.YOURNAME.workers.dev";
   ```

4. Upload the file to your GitHub repository and wait for the green tick.

## Test it

1. Open your live website and place an order as a buyer, using a WhatsApp number that has joined the sandbox.
2. The OTP arrives on that WhatsApp number by itself.
3. Type the OTP and press **Confirm order**. The bill arrives on WhatsApp by itself.

If `API_URL` is left empty, the website goes back to the manual way (WhatsApp opens and the buyer presses send).

## How the OTP is kept safe

- The server creates the OTP. The website never receives it, only a signed token that proves an OTP was issued.
- The server checks the typed OTP against that token, so the OTP cannot be read from the browser.
- The OTP expires after 10 minutes, and the website allows 5 tries per OTP.
- The Worker only accepts requests from your website address (`ALLOWED_ORIGIN`).

## Limits to know

- **Sandbox is for testing only.** Each receiving phone must join first, and the sandbox number is shared. To message real customers without the join step you need a WhatsApp Business sender approved by Twilio, and approved message templates for OTPs.
- **Costs.** Cloudflare's free plan is enough for a project. Twilio WhatsApp messages are charged per message after the trial credit.
- **Orders still live in each visitor's browser.** The server only sends messages. For shared data across devices you also need a database such as Firebase or Supabase.
- **Brute-force guard is basic.** A determined attacker could try many OTPs by calling the Worker directly. For a real launch, add rate limiting in Cloudflare (Security → WAF → Rate limiting rules).
- **The farmer is not messaged automatically.** The farmer still uses the order buttons in the dashboard. A server could also send the farmer a message when an order is confirmed.
