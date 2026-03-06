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


## 🧠 Key Technical Decisions

### 1. Deterministic Algorithm First, AI Second

Instead of generating entire diet plans directly using AI, I designed a **deterministic nutrition algorithm** that calculates user calorie requirements and macro targets based on structured inputs. The algorithm generates meal plans using a curated food database with macro and micronutrient data standardized per 100 grams.

AI is used only as a **validation and correction layer**, where the generated weekly plan is sent to OpenAI to check for suitability, dietary restrictions, and potential mismatches. This approach ensures mathematical macro accuracy while still benefiting from AI’s contextual reasoning.

Why this approach:
- Deterministic logic ensures predictable nutrition outcomes
- AI improves personalization without sacrificing reliability
- Reduces risk of hallucinated or nutritionally incorrect plans


### 2. Standardizing Nutrition Data Per 100g

The food database was designed with all macro and micronutrient values normalized **per 100 grams of food**.

Example fields include:
- calories
- protein
- carbs
- fats
- fiber
- micronutrients

This decision made it possible to **dynamically scale food quantities** to match a user’s macro requirements while maintaining nutritional accuracy.

Benefits of this design:
- Simplified quantity scaling calculations
- Reusable food dataset across different meal plans
- Easy macro aggregation for each meal and entire day


### 3. Separation of Meal Logic and Recipe Database

Meal generation and recipe information were intentionally kept **in separate data structures**.

The diet generation system produces a weekly plan containing:
- meal name
- quantity
- macro values

Recipe details such as:
- ingredients
- cooking steps
- ingredient quantities

are stored in a **separate recipe database**.

This architecture allows:
- recipes to be updated independently of meal generation logic
- new recipes to be added without modifying the diet algorithm
- easier content management by non-engineering team members

---

## ⚙️ Challenges & Solutions

### Handling Dietary Restrictions While Maintaining Macro Balance

One of the key challenges was generating meal plans that satisfy **multiple user constraints simultaneously**, such as calorie targets, macro distribution, dietary restrictions, food preferences, and meal timing.

Initially, some generated plans would technically meet macro requirements but include foods that conflicted with a user's dietary preferences or restrictions.

To solve this, I implemented a **two-stage validation system**.

First, the algorithm filters foods using labels and compatibility tags such as vegetarian, vegan, carb source, or meal pairing rules. This significantly reduces incompatible combinations during generation.

Second, the generated weekly plan is sent to an AI validation step where the user profile and meal plan are analyzed together. If the AI identifies any problematic meals, it replaces only the affected meal block instead of regenerating the entire plan.

This hybrid approach allowed the system to maintain **nutritional accuracy, personalization, and flexibility**, while avoiding the unpredictability of fully AI-generated meal plans.

## 🧰 Engineering Philosophy

I prefer building lightweight custom solutions when existing tools introduce unnecessary complexity or fail to meet product requirements. In fast-moving startup environments, shipping reliable systems quickly often requires evaluating whether to integrate external tools or build targeted internal solutions.

### Example 1: Custom Real-Time Messaging Layer

During development of the in-app group communication system, I initially attempted to integrate Socket.IO for real-time messaging. After multiple debugging attempts and integration issues that blocked progress, I evaluated the system requirements and decided to implement a simplified custom real-time messaging layer tailored to our use case.

Within a few hours, I implemented a lightweight event-based communication system that handled message broadcasting and state synchronization for group chats. Because the implementation was designed specifically for our application flow, it removed unnecessary complexity and worked reliably for the real-time communication features used inside the 21-day challenge groups.

This experience reinforced an important engineering principle: sometimes a **focused custom solution can be more maintainable than a heavy general-purpose framework**.


### Example 2: Custom Step Tracking Module for Android

The fitness platform required accurate step tracking for daily activity challenges. Initially, the plan was to integrate Google Fit APIs, but many users did not have Google Fit installed on their devices, which created a major adoption barrier.

To solve this, I built a **custom step tracking module** that accessed the Android step counter sensor directly. The module collected raw step data and passed it through a filtering algorithm to normalize step counts and avoid inaccurate spikes from sensor noise.

This allowed step tracking to function reliably even without external health apps.

Later, the system was migrated to **Google Health Services**, which is pre-installed on most Android devices and provides a more standardized API. Because the application architecture separated step tracking logic from the data source, the migration was straightforward.

This approach allowed us to ship the feature quickly while still maintaining the flexibility to adopt a more scalable solution later.
