# 🍔🍜 Creative Service Builder (Portfolio Prototype)

🔗 **[Live Demo: Burger & Ramen Builder](https://pewpewburger.netlify.app/)**

An interactive, playful web prototype designed for a freelance designer's portfolio. Instead of a traditional static pricing table or list of offerings, potential clients "build" their custom project package like a **Burger** or **Ramen Bowl**—where each ingredient represents a specific design service or deliverable.

Built as a lightweight, zero-dependency single-file prototype using vanilla HTML, CSS, and JavaScript.

## 🎯 Concept

Freelance service menus can often feel dry or overwhelming. This prototype gamifies client discovery by turning project scoping into a familiar, fun interaction:
* **Meal Modes (e.g., Burger vs. Ramen):** Represent different core disciplines or project tiers (such as *Brand Identity* vs. *UI/UX & Web Design*).
* **Ingredient Categories:** Group deliverables logically (e.g., *Buns/Base = Strategy*, *Patty/Protein = Core Design*, *Toppings/Extras = Add-ons & Motion*).
* **Live Visual Stack:** Gives clients immediate, visual feedback as they assemble their custom project scope.

## ✨ Features

* **Service Track Switcher:** Toggle between different service packages (currently prototyped as **Burger** and **Ramen**) via a dropdown selector.
* **Collapsible Deliverable Accordions:** Clean `<details>`/`<summary>` menus keep the interface uncluttered while organizing dozens of potential services.
* **Live Scope Summary:** Displays selected deliverables grouped by category as clean UI tags for easy review.
* **Real-Time Visual Preview:**
  * **Stack Mode (Burger):** Dynamically stacks CSS-illustrated layers in a structured hierarchy regardless of the order the client clicks them.
  * **Bowl Mode (Ramen):** Compiles selected services into a structured summary card.
* **Responsive Layout:** Adapts seamlessly from a two-column desktop split-screen to a single-column mobile view.
* **Zero Dependencies:** Pure HTML, CSS, and JS—easy to embed into an existing portfolio site, Webflow/Framer custom code block, or host standalone.

## 🛠️ Tech Stack

* **HTML5:** Semantic structure and native `<details>`/`<summary>` accordions.
* **CSS3:** CSS Grid, Flexbox, custom CSS layer art, and responsive media queries.
* **Vanilla JavaScript (ES6+):** Dynamic DOM rendering, event delegation, and state management.

## 🚀 Getting Started

No build tools, package managers, or local servers are required:

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser.

## 🔧 Customizing for Production

To swap the placeholder food items with actual freelance design services, update the `services` object inside the `<script>` tag in `index.html`:

```javascript
const services = {
  "Brand Identity (Burger)": {
    "Foundation": ["Brand Strategy", "Competitor Audit", "Tone of Voice"],
    "Core Visuals": ["Primary Logo", "Color Palette", "Typography System"],
    "Collateral": ["Business Cards", "Social Media Kit", "Brand Guidelines"]
  },
  "UI/UX & Web (Ramen)": {
    "Research": ["User Flows", "Wireframing", "UX Audit"],
    "Design": ["Landing Page", "Multi-Page Website", "Design System"],
    "Extras": ["Interactive Prototype", "Micro-animations", "Framer Build"]
  }
};
```
*(Note: If you rename the keys in `services`, remember to update the corresponding `burgerOrder` array and `currentService === "Burger"` check in the script.)*

## 💡 Next Steps for the Portfolio

* **Service Descriptions & Tooltips:** Show brief explanations or deliverable timelines when hovering over an ingredient/service.
* **Estimated Pricing / Timeline:** Calculate a ballpark project quote or estimated turnaround time as services are added.
* **"Send My Order" Inquiry Form:** Connect the selected service tags to a contact form or pre-filled `mailto:` link so clients can submit their custom package directly.
* **Custom Brand Styling:** Replace the prototype colors and fonts with the designer's personal brand identity.
