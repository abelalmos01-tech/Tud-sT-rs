# Tud-sT-rs
// Ehhez a fájlhoz telepíteni kell: npm install express stripe openai cors dotenv
require('dotenv').config();
const express = require('express');
const Stripe = require('stripe');
const { OpenAI } = require('openai');
const cors = require('cors');

const app = express();
app.use(cors()); // Engedélyezi, hogy a React oldalad kommunikáljon ezzel a szerverrel
app.use(express.json());

// 1. Beállítások (Ezeket a .env fájlban kell tárolnod titokban!)
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// --- 2. FIZETÉSI RENDSZER (Stripe) ---

// Ez hozza létre a fizetési linket, amikor a "Próbaidőszak" gombra kattintanak
app.post('/create-checkout-session', async (req, res) => {
  try {
    const session = await stripe.checkout.sessions.create({
      payment_method_types: ['card'],
      mode: 'subscription', // Előfizetés mód
      line_items: [
        {
          price: process.env.STRIPE_PRICE_ID, // A terméked ID-ja a Stripe-tól
          quantity: 1,
        },
      ],
      subscription_data: {
        trial_period_days: 30, // Itt állítjuk be a 30 napos ingyenességet!
      },
      success_url: `${process.env.CLIENT_URL}/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.CLIENT_URL}/cancel`,
    });

    res.json({ url: session.url });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// --- 3. AI KOMMUNIKÁCIÓ (OpenAI) ---

// Ez válaszol a Chat üzenetekre
app.post('/api/chat', async (req, res) => {
  const { message, userCredit } = req.body;

  // Ellenőrzés: Van-e joga a felhasználónak használni?
  if (userCredit <= 0) {
    return res.status(403).json({ error: "Nincs több kredited. Fizess elő!" });
  }

  try {
    const completion = await openai.chat.completions.create({
      messages: [{ role: "system", content: "Te egy segítőkész oktató AI vagy." }, { role: "user", content: message }],
      model: "gpt-4o-mini",
    });

    res.json({ 
      reply: completion.choices[0].message.content,
      creditsRemaining: userCredit - 1 // Csökkentjük a kreditet
    });
  } catch (error) {
    res.status(500).json({ error: "AI Hiba" });
  }
});

// --- 4. KÉP GENERÁLÁS (DALL-E 3) ---

app.post('/api/generate-image', async (req, res) => {
  const { prompt, isPremium } = req.body;

  if (!isPremium) {
    return res.status(403).json({ error: "Ez csak PRO funkció!" });
  }

  try {
    const image = await openai.images.generate({ 
      model: "dall-e-3", 
      prompt: prompt 
    });

    res.json({ imageUrl: image.data[0].url });
  } catch (error) {
    res.status(500).json({ error: "Kép generálási hiba" });
  }
});

// Szerver indítása
app.listen(3001, () => console.log('A szerver fut a 3001-es porton'));
