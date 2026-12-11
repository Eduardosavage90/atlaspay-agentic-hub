# AtlasPay Agentic Commerce Hub

An open agentic website built on the **Open Agentic Web (MVP Spec v0.2)** standard by Cognizant AI Lab, MIT NANDA, and Mozilla Otari.

## Live Deployment & Verification
- **Live Agentic Website:** https://atlaspay-agentic-hub.vercel.app
- **GitHub Repository:** https://github/com/Eduardosavage90/atlaspay-agentic-hub
- **Agent Manifest:** https://atlaspay-agentic-hub.vercel.app/agent-manifest.json
- **Network Definition:** https://atlaspay-agentic-hub.vercel.app/atlaspay_commerce.network.json
- **Well-Known Descriptor:** https://atlaspay-agentic-hub.vercel.app/.well-known/nsdeploy.json
- **Partner Verification:** Verified with `check_partner.mjs` (`OK: can be called from other sites`).

## Multi-Agent Architecture & Website Actions
- **`commerce_concierge` (Front Agent):** Coordinates catalog discovery, multi-currency pricing (`USD`, `EUR`, `AOA`, `BRL`, `NGN`, `GBP`), cart updates, and confirmed order execution.
- **`pricing_logistics_specialist`:** Computes regional air-freight rates by package weight and destination zone (`Africa`, `Europe`, `Americas`, `Asia`).
- **Registered Browser Actions:** `website_get_commerce_state` (read), `website_set_preferences` (write), `website_add_to_cart` (write), `website_place_order` (irreversible with explicit visitor confirmation).

## How to Run Locally
1. Serve `web/` with CORS headers enabled (`Access-Control-Allow-Origin: *`).
2. Open in any modern browser and configure your preferred LLM provider key (**Mozilla Otari**, **OpenRouter**, **Groq**, **Google AI Studio**, or **OpenAI**) in **AI model settings**.
