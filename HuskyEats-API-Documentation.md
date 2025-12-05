## Introduction
The HuskyEats API exposes RESTful JSON endpoints for dining halls, menus, and nutrition information. This page summarizes the main endpoint groups and usage patterns. For the complete reference, that includes all parameters and response schemas, see the live Swagger UI [here](https://husky-eats.onrender.com/api/docs/).

## Endpoint Groups

- ### dininghall
These endpoints will return data regarding dining halls
| Method | Path | Query Params | Description |
|--------|------|--------------|-------------|
| GET | `/dininghall` |  | List all dining halls |
| GET | `/dininghall/{id}` |  | Get data for a single hall |

- ### menu
This endpoint will return menus
| Method | Path | Query Params | Description |
|--------|------|--------------|-------------|
| GET | `/menu` | `hallid`: Dining hall ID<br>`meal`: Meal time<br>`date`: Date (YYYY-MM-DD) | Lists items on the menu |
- ### menuitem
These endpoints will return menu items and their nutrition facts as well as upsert new menu items
| Method | Path | Query Params | Description |
|--------|------|--------------|-------------|
| POST | `/menuitem` |  | Upsert menu items to database |
| GET | `/menuitem` |  | List all menu items |
| GET | `/menuitem/{id}` |  | Fetch an item's nutrition facts |

- ### nutrition
This endpoint will upsert new nutrition facts
| Method | Path | Query Params | Description |
|--------|------|--------------|-------------|
| POST | `/nutrition` |  | Upsert nutrition facts to database |

## Schemas
The database stores its data using three different data models. The API uses these to represent information and also expects data to be in the form of these models.
- ### DiningHall
```
id: integer
name: string
wdbreakfast: string
wdlunch: string
wddinner: string
wesatbreakfast: string
wesunbreakfast: string
webrunch: string
wedinner: string
latenight: string
haslatenight: boolean
hasgrabngo: boolean
```
- ### MenuItem
```
id: integer
name: string
meal: string
hallid: integer
date: string date
station: string
```
- ### Nutrition Facts
```
name: string
vegan: boolean
vegetarian: boolean
glutenfriendly: boolean
smartcheck: boolean
lesssodium: boolean
nogarliconion: boolean
containsnuts: boolean
servingsize: string
calories: integer
totalfat_g: integer
saturatedfat_g: integer
transfat_g: integer
cholesterol_mg: integer
sodium_mg: integer
calcium_mg: integer
iron_mg: integer
totalcarbohydrate_g: integer
dietaryfiber_g: integer
totalsugars_g: integer
addedsugars_g: integer
protein_g: integer
vitamind_mcg: integer
potassium_mg: integer
allergens: string
```

## Example Usage

- Get menu for a specific hall, meal time, and date  
`GET /menu?hallId=16&meal=lunch&date=2025-12-05`  
Example output:
```JSON
[
  {
    "id": 0,
    "name": "string",
    "meal": "string",
    "hallid": 0,
    "date": "2025-12-05",
    "station": "string"
  }
]
```

- Look at nutrition facts of specific menu item  
`GET /menuitem/300870`  
Example output:
```JSON
{
  "name": "string",
  "vegan": true,
  "vegetarian": true,
  "glutenfriendly": true,
  "smartcheck": true,
  "lesssodium": true,
  "nogarliconion": true,
  "containsnuts": true,
  "servingsize": "string",
  "calories": 0,
  "totalfat_g": "number",
  "saturatedfat_g": "number",
  "transfat_g": "number",
  "cholesterol_mg": "number",
  "sodium_mg": "number",
  "calcium_mg": "number",
  "iron_mg": "number",
  "totalcarbohydrate_g": "number",
  "dietaryfiber_g": "number",
  "totalsugars_g": "number",
  "addedsugars_g": "number",
  "protein_g": "number",
  "vitamind_mcg": "number",
  "potassium_mg": "number",
  "allergens": "string"
}
```
- Find details about a specific dining hall  
`GET /dininghall/5`  
Example output:
```JSON
{
  "id": 0,
  "name": "string",
  "wdbreakfast": "string",
  "wdlunch": "string",
  "wddinner": "string",
  "wesatbreakfast": "string",
  "wesunbreakfast": "string",
  "webrunch": "string",
  "wedinner": "string",
  "latenight": "string",
  "haslatenight": true,
  "hasgrabngo": true
}
```