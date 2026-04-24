# Card database/Metadata
https://tcgcsv.com/
we get all the card metadata and images from this API

# API 1: Card Identification API 
## API Name: IdentifyCard 
- Method: POST 
- Input: Image file (base64 encoded or multipart form-data) 
- Output: 
    - Card ID (unique identifier) 
    - Card name 
    - Card set 
    - Card type (e.g., Pokémon, Trainer, Energy) 
    - Confidence score (0-1) 
- Module: Card Recognition 
- Related Database Table(s): Cards, CardImages 
# API 2: Trade Data API 
## API Name: GetTradeData 
- Method: GET 
- Input: Card ID 
- Output: 
    - Current market price 
    - Price history (last 30 days) 
    - Trade volume 
    - Popularity ranking 
- Module: Trade Analytics 
- Related Database Table(s): TradeHistory, MarketPrices 
# API 3: Meta Data API 
## API Name: GetCardMetaData 
- Method: GET 
- Input: Card ID 
- Output: 
    - Card stats (HP, attack power, defense, etc.) 
    - Card rarity 
    - Edition and release date 
    - Legal formats (Standard, Expanded, etc.) 
- Module: Card Info 
- Related Database Table(s): Cards, CardStats, Formats 
# API 4: Strategy Assistance API 
## API Name: GetStrategyTips 
- Method: POST 
- Input: 
    - Card ID
    - Player deck composition (list of Card IDs) 
- Output: 
    - Suggested strategies 
    - Synergistic cards 
    - Weaknesses and counters 
- Module: AI Strategy Assistant 
- Related Database Table(s): Cards, Decks, StrategyTips 
# API 5: User Deck Management API 
## API Name: SaveUserDeck 
- Method: POST 
- Input:
    - User ID 
    - Deck name 
    - List of Card IDs with quantities 
- Output: 
    - Confirmation of save 
    - Deck ID 
- Module: User Management 
- Related Database Table(s): Users, Decks, DeckCards 

User Action: User scans a Pokémon card using their phone camera.
API: The app sends the scanned image to the IdentifyCard API (POST).
Backend:
The backend processes the image using an image recognition model to identify the card.
It queries the Cards database to retrieve card details.
The card ID and user deck (if any) are sent to the GetStrategyTips API for AI-generated strategy advice.
Database:
The Cards table is accessed for card information.
The Decks and StrategyTips tables are queried to generate tailored strategy tips.
Response:
The app receives card details and strategy tips.
UI displays card info and suggested strategies to the user.

API Used: GetStrategyTips
Input: Card ID, Player deck composition (list of Card IDs)
Output: Suggested strategies, synergistic cards, weaknesses, and counters
UI Placement:
After card identification, the app shows a “Strategy Tips” section.
This section dynamically updates based on the cards scanned and user’s deck.

Invalid Input:
If the image is corrupted or in an unsupported format: IdentifyCard API returns 400 error “Invalid image format.”
prompts the user to upload again.
Missing Data:
card ID is not found error: GetCardMetaData returns 404 error “Card data not found.”
System Error:
Service unavailable: error 500 “Profile inaccessible at this time. Please try again later”
automatically tries again later.
(The following examples are not real, and use Randomly generated URL’s and keys)
API 1: IdentifyCard
Request (POST)
json
{
  "image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEASABIAAD..." 
}

Response (200 OK)
json
{
  "cardId": "xy123",
  "cardName": "Pikachu",
  "cardSet": "XY - Evolutions",
  "cardType": "Pokémon",
  "confidenceScore": 0.97
}

Error Response (400 Invalid Input)
json
{
  "error": "Invalid image format or corrupted file"
}

API 2: GetTradeData
Request (GET)
/api/trade-data?cardId=xy123

Response (200 OK)
json
{
  "cardId": "xy123",
  "currentMarketPrice": 15.75,
  "priceHistory": [
    {"date": "2026-03-01", "price": 14.50},
    {"date": "2026-03-15", "price": 15.00},
    {"date": "2026-04-01", "price": 15.75}
  ],
  "tradeVolume": 1200,
  "popularityRanking": 45
}

Error Response (404 Missing Data)
json
{
  "error": "Trade data not found for cardId: xy123"
}

API 3: GetCardMetaData
Request (GET)
/api/card-meta?cardId=xy123

Response (200 OK)
json
{
  "cardId": "xy123",
  "hp": 60,
  "attackPower": 50,
  "defense": 40,
  "rarity": "Rare Holo",
  "edition": "1st Edition",
  "releaseDate": "2016-08-15",
  "legalFormats": ["Standard", "Expanded"]
}

Error Response (404 Missing Data)
json
{
  "error": "Card metadata not found for cardId: xy123"
}

API 4: GetStrategyTips
Request (POST)
json
{
  "cardId": "xy123",
  "playerDeck": ["xy123", "sm456", "bw789", "dp321"]
}

Response (200 OK)
json
{
  "cardId": "xy123",
  "strategyTips": [
    "Use Pikachu's 'Thunderbolt' attack to quickly disable Water-type opponents.",
    "Pair with Electric Energy cards for maximum damage output.",
    "Avoid Grass-type opponents; consider adding 'Fire' type cards to your deck."
  ],
  "synergisticCards": ["sm456", "dp321"],
  "weaknesses": ["Grass", "Ground"]
}

Error Response (400 Invalid Input)
json
{
  "error": "Invalid deck composition or missing card IDs."
}

API 5: SaveUserDeck
Request (POST)
json
{
  "userId": "user789",
  "deckName": "Electric Surge",
  "cards": [
    {"cardId": "xy123", "quantity": 2},
    {"cardId": "sm456", "quantity": 3},
    {"cardId": "bw789", "quantity": 1}
  ]
}

Response (200 OK)
json
{
  "message": "Deck saved successfully.",
  "deckId": "deck456"
}

Error Response (500 System Error)
json
{
  "error": "Unable to save deck due to server error. Please try again later."
}
