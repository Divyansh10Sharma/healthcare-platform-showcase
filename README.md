# 🥗 AI Powered Diet Plan Generator  
### Personalized Nutrition Engine Built at Train Rex

---

## 🚀 Overview

The **AI Powered Diet Plan Generator** is a personalized nutrition system that creates structured weekly meal plans based on user goals, dietary preferences, and health constraints.

It combines **deterministic nutrition algorithms** with **AI-based validation** to generate practical, macro-balanced, and user-specific meal plans at scale.

This system was built to automate preventive healthcare delivery inside the Train Rex platform.

---

## 🎯 What the Product Does

- Collects structured user health and lifestyle inputs through **11 onboarding questions**
- Calculates **maintenance calories and macro targets**
- Generates a **goal-based weekly meal plan**
- Ensures macro and micronutrient balance
- Adjusts food volume distribution intelligently across the day
- Validates the final plan using AI for suitability
- Displays meals in an intuitive **card-based UI**
- Provides detailed recipes with dynamically scaled ingredient quantities

---

## 👨‍💻 My Role

**Full Stack Engineer and System Designer**

I was responsible for:

- Designing the nutrition algorithm and data model
- Building the structured food database
- Implementing calorie and macro calculation logic
- Integrating OpenAI APIs for meal validation
- Designing and building the frontend meal experience
- Creating dynamic recipe scaling logic
- Deploying and integrating the system into the Train Rex mobile app

---

## 🧠 System Workflow

---

### 1️⃣ User Profiling Engine

Users answer 11 questions covering:

- Age, gender, height, weight
- Fitness goals
- Dietary restrictions
- Food preferences
- Activity level
- Meals per day

From this data, the system calculates:

- Basal Metabolic Rate
- Maintenance calories
- Target calorie adjustment
- Macro distribution

---

### 2️⃣ Food Intelligence Database

The system uses a structured database of approximately **1000 food items**.

Each food item includes:

- Macros per 100 grams
- Micronutrient values
- Category labels
- Compatible food pairings

Example structure:

```json
{
  "name": "Aamras",
  "calories": 60,
  "protein": 0.6,
  "carbs": 15.0,
  "fats": 0.2,
  "fiber": 1.8,
  "micros": [
    { "vitaminC": 28 },
    { "vitaminA": 54 },
    { "potassium": 168 },
    { "magnesium": 10 }
  ],
  "label": ["fruit", "dessert", "beverage", "sweet", "veg", "vegan", "carb"],
  "possiblePairs": ["flatbread", "snack", "meal"]
}
```
All values are standardized per **100 grams** to allow dynamic quantity scaling.

---

### 3️⃣ Meal Generation Algorithm

The custom-built algorithm:

- Matches user macro targets with food labels
- Selects compatible food pairings
- Dynamically adjusts food quantities to meet macro goals
- Ensures micronutrient diversity
- Distributes calorie density intelligently:
  - Higher intake during active hours
  - Lower volume during late evening meals

The output is a structured **weekly plan object** ready for validation.

---

### 4️⃣ AI Validation Layer

After the weekly plan is generated:

- User profile and meal plan are sent to the **OpenAI API**
- The AI reviews meal suitability and restriction compliance
- Flags incompatible meals
- Replaces specific meal blocks if needed

This hybrid architecture ensures:

- Mathematical macro precision
- Context-aware personalization
- High reliability and safety

---

### 5️⃣ Frontend User Experience

Users see:

- Day-wise meal cards
- Macro breakdown per meal
- Food images
- Total daily nutrition summary

When a user taps a meal card:

- Full recipe is displayed
- Ingredient list is shown
- Quantities are calculated dynamically based on portion size
- Scaling is handled using per 100 gram recipe data

---

## 🏗 Architecture Decisions

- Used deterministic macro calculations for nutritional accuracy
- Used AI only for validation, not full meal generation
- Standardized food database per 100 grams for flexible scaling
- Separated meal logic and recipe database for modularity
- Designed weekly plan as a structured object for future expandability
- Built system to scale across thousands of users

---

## 🛠 Tech Stack

### Frontend
- React Native
- Tailwind CSS

### Backend
- Python Flask
- REST APIs

### Database
- Firebase
- Structured food and recipe collections

### AI Integration
- OpenAI API for contextual validation

### Payments & Infrastructure
- Razorpay
- Cloud-based deployment environment

---

## 📈 Impact

- Automated personalized nutrition planning at scale
- Reduced manual dietitian workload
- Improved user adherence through structured meal timing
- Enabled scalable preventive healthcare delivery

---

## 🔮 Future Improvements

- Adaptive learning based on user adherence data
- Real-time grocery list generation
- AI-powered ingredient substitution engine
- Integration with wearable health data
