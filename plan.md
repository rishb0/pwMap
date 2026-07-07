# passwdMap

- **passwdMap** is an open-source password wordlist generator for security research and authorized password auditing.
    
- It uses a person's information (or public data) to generate passwords that people are likely to choose.
    
- Instead of using only leaked password lists, it creates new password candidates using real-world password patterns.
    
- The tool collects identity data, creates useful combinations, applies password formulas and mutations, and generates a final wordlist.
    
- It includes databases of names, places, common words, and password patterns, making it easy to generate customized wordlists.
    
- Its modular design allows anyone to add new data, formulas, and patterns without changing the main program.
    

---

## Main Flow

```text
Data (Existing DB or ask from user)
        ↓
Normalize Data
        ↓
Make Combinations
        ↓
Password Patterns DB
        ↓
Generate Wordlist
```

---

# 1. Target Individual

## 1.1 Collect all information of an individual

- **Input 1 (Core):**
    
    - First Name, Last Name / Surname, Nickname, Father / Mother / Spouse / Pet (whichever known), Full DOB (day, month, year), Mobile Number, City
        
- **Input 2 (Extras):**
    
    - Middle Name, Username, Display Name, Email Username, Brother, Sister, Husband, Wife, Boyfriend, Girlfriend, Son, Daughter, Best Friend, Anniversary, Marriage Date, Joining Date, Admission Year, Graduation Year, Alternate Number, PIN Code, House Number, Flat Number, Lucky Number, Favourite Number, Vehicle Number, Roll Number, Employee ID, Village, Town, District, State, Country, Colony, Street, Apartment, Landmark, School, College, University, Degree, Branch, Department, Company, Office, Profession, Designation, God, Goddess, Guru, Temple, Festival, Religious Word, Mantra, Bike, Car, Movie, Actor, Actress, Cricketer, Footballer, Team, Song, Food, Brand, Colour, Animal, Laptop Brand, Phone Brand, WiFi SSID, Router Name, Hostname, Device Model
        

## 1.2 Format data in JSON

- Normalize data (put all data in a consistent format (lowercase), clean, etc.).
    
- Save all user input data in `raw_data.json`.
    
- Inputs and JSON format will be modified after deciding patterns.
    

## 1.3 Make combinations (Identity Generation) based on `individual_target_combination_patterns`

- `algorithm_to_make_pattern(raw_data.json)` → `combinations.txt`
    
- `combinations.txt` will have one CSV entry per line for a unique combination. Each extra is included in every applicable combination.
    

## 1.4 Generate wordlist according to Password Patterns DB

- (Each password pattern) × (`combinations.txt`) = `wordlist.txt`
    

---

# 2. Target Unknown

## 2.1 Fetch data from Database

(Premade DB of names, surnames, DOB, numbers, etc.)

- User will select what types of extra data they want to include (religion, city, place, etc.).
    
- Use primary data by default (names, DOB, mobile number, etc.).
    
- Take DOB range and mobile number style (country code).
    

## 2.2 Format data in JSON

- Names of all user-selected data lists and default selected lists will be stored in `raw_data.json`.
    
- Normalize data (remove duplicates, clean, etc.).
    

## 2.3 Make combinations (Identity Generation)

Based on `unknown_target_combination_patterns`.

## 2.4 Generate wordlist according to Password Patterns DB

---

# TO Make

- Raw Information Database
    
- Input Data Format in JSON
    
- Password Patterns DB (training by LLM for all wordlists)
    
- Combination Pattern
    
    - `unknown_target_combination_patterns` (combination based on all user-selected data lists)
        
    - `individual_target_combination_patterns` (combination based on all user-entered data and extra fields)
        

---

# Databases

## Raw Information Database

List of:

- Names
    
- Surnames
    
- Religion
    
- God Names
    
- Company Names
    
- Animal Names
    
- Vegetables
    
- Fruits
    
- Item Names
    
- Special Characters
    
- Place Names (City, State, Colony, Country, Continent)
    
- Default Passwords
    
- Usernames
    
- etc.
    

---

## Input Data Format in JSON

### Individual Target

```json
{
  "target_id": "target_date_time_here",
  "mode": "unknown_target",
  "data": {
    "first_name": "Rahul",
    "last_name": "Sharma",
    "nickname": "Rahu",
    "loved_one_name": "Priya",
    "dob_day": 15,
    "dob_month": 5,
    "dob_year": 2003,
    "mobile_number": "9876543210",
    "city": "Bhopal",
    "extras": [
      "Suresh",
      "Tommy",
      "Krishna",
      "Diwali",
      "462001",
      "Bhopal Steel",
      "Honda",
      "9012"
    ]
  }
}
```

### Unknown Target

```json
{
  "target_id": "unknown_2026_07_08",
  "mode": "unknown_target",
  "selected_lists": [
    "first_name",
    "surname",
    "dob_year",
    "mobile_number",
    "city",
    "god",
    "company_brand"
  ]
}
```

---

## Combination Pattern

- `unknown_target_combination_patterns` (combination based on all user-selected data lists)
    
- `individual_target_combination_patterns` (combination based on all user-entered data and extra fields)

