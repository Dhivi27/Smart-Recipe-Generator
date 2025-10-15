# Smart Recipe Chatbot 🍳

A beautiful, interactive recipe chatbot that suggests recipes based on your ingredients and provides step-by-step cooking instructions with timers.

## ✨ Features

- 🎨 **Beautiful UI**: Modern, colorful interface with gradient backgrounds
- 🤖 **Smart Recipe Matching**: Finds recipes based on your available ingredients
- ⏱️ **Cooking Timers**: Built-in timers for each cooking step
- 🍽️ **Recipe Cards**: Visual recipe cards with images and nutrition info
- 📱 **Responsive**: Works on desktop and mobile devices
- 🚀 **Standalone**: No server needed - just open the HTML file!

## 🚀 Quick Start

1. **Download `index.html`**
2. **Double-click to open** in your web browser
3. **Start chatting!** Tell the bot what ingredients you have

### Example Conversations:
- *"I have rice, tomato, and onion"*
- *"How do I make spinach omelette?"*
- *"What ingredients do I need for garlic butter pasta?"*
- *"Show me vegan recipes"*

## 🍽️ Sample Recipes Included

- 🍅 **Tomato Rice** - Vegetarian, Vegan
- 🥚 **Spinach Omelette** - Vegetarian, High Protein  
- 🥗 **Chickpea Salad** - Vegan, High Protein
- 🍝 **Garlic Butter Pasta** - Vegetarian
- 🐔 **Chicken Stir Fry** - High Protein, Low Carb
- 🌾 **Quinoa Power Bowl** - Vegan, High Protein, Gluten-Free

## 🎯 How It Works

1. **Ingredient Matching**: Smart algorithm matches your ingredients to recipes
2. **Recipe Suggestions**: Shows multiple recipe options with nutrition info
3. **Step-by-Step Instructions**: Detailed cooking steps with suggested timing
4. **Interactive Timers**: Click to start/stop timers for each cooking step
5. **Visual Cards**: Beautiful recipe cards with images and diet labels

## 📁 Project Structure

```
Smart Recipe Chatbot/
└── index.html          # Complete standalone application
```

That's it! Just one file contains everything you need.

## 🎨 Features in Detail

### Smart Recipe Matching
- Recognizes ingredients from natural language
- Suggests recipes based on what you have
- Shows nutrition information and diet labels

### Interactive Cooking Timers
- Built-in timers for each cooking step
- Visual countdown display
- Audio alerts when time is up
- Start/stop controls for each timer

### Beautiful Interface
- Gradient background with warm colors
- Glass-morphism chat bubbles
- Responsive design for all devices
- Smooth animations and transitions

## 🌐 Browser Compatibility

Works in all modern browsers:
- ✅ Chrome
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 🚀 Deployment Options

### Local Use
Just open `index.html` in any web browser!

### Web Hosting
Upload `index.html` to any web hosting service:
- GitHub Pages
- Netlify
- Vercel
- Firebase Hosting
- Any static file hosting

### Sharing
- Send the HTML file to friends
- Host it on your website
- Use it offline (no internet required after loading)

## 🛠️ Customization

Want to add more recipes? Edit the `RECIPES` array in the JavaScript section of `index.html`:

```javascript
const RECIPES = [
  {
    id: 'your_recipe',
    name: 'Your Recipe Name',
    ingredients: ['ingredient1', 'ingredient2'],
    diet_labels: ['vegetarian'],
    nutrition: { calories: 300, protein_g: 15, carbs_g: 40, fat_g: 10 },
    image: 'https://your-image-url.com',
    steps: [
      { text: 'Step 1 description', suggested_minutes: 5 },
      { text: 'Step 2 description', suggested_minutes: 10 }
    ]
  }
];
```

## 📱 Mobile Friendly

The chatbot is fully responsive and works great on:
- 📱 Smartphones
- 📱 Tablets
- 💻 Laptops
- 🖥️ Desktop computers

## 🎉 Enjoy Cooking!

Your Smart Recipe Chatbot is ready to help you discover delicious recipes and cook with confidence. Just open `index.html` and start chatting!

---

**Made with ❤️ for food lovers everywhere! 🍳✨**