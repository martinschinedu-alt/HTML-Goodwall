I can help you create an HTML page with a fun fact! Here's a simple, well-structured HTML page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fun Fact</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .container {
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            text-align: center;
            max-width: 600px;
            margin: 20px;
        }
        
        h1 {
            color: #333;
            margin-bottom: 20px;
        }
        
        .fact {
            font-size: 18px;
            line-height: 1.6;
            color: #555;
            background: #f0f0f0;
            padding: 20px;
            border-left: 5px solid #667eea;
            border-radius: 5px;
            margin: 20px 0;
        }
        
        button {
            background-color: #667eea;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #764ba2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎉 Fun Fact</h1>
        <div class="fact">
            Honey never spoils! Archaeologists have found 3,000-year-old honey in Egyptian tombs that was still perfectly edible.
        </div>
        <button onclick="getNewFact()">Get Another Fun Fact</button>
    </div>

    <script>
        const facts = [
            "Honey never spoils! Archaeologists have found 3,000-year-old honey in Egyptian tombs that was still perfectly edible.",
            "Octopuses have three hearts: two pump blood to the gills, while the third pumps it to the rest of the body.",
            "A group of flamingos is called a 'flamboyance'.",
            "Bananas are berries, but strawberries are not!",
            "The shortest war in history lasted only 38 to 45 minutes between Britain and Zanzibar in 1896.",
            "Butterflies taste with their feet to determine if a plant is suitable for laying eggs.",
            "Cows have best friends and get stressed when separated from them.",
            "A day on Venus is longer than a year on Venus."
        ];

        function getNewFact() {
            const randomIndex = Math.floor(Math.random() * facts.length);
            document.querySelector('.fact').textContent = facts[randomIndex];
        }
    </script>
</body>
</html>
```

This HTML page includes:

✨ **Features:**
- **Beautiful gradient background** with a purple theme
- **Centered card layout** with a white container
- **Fun fact display** with nice styling
- **Interactive button** to load new random fun facts
- **Responsive design** that works on mobile and desktop
- **8 pre-loaded fun facts** that display randomly

You can save this as an `.html` file and open it in any web browser. Click the "Get Another Fun Fact" button to see different facts!

Would you like me to modify the styling, add more facts, or make any other changes to the page?# HTML-Goodwall

