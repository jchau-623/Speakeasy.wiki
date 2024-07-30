## User Document Model
```
{
  "_id": "ObjectId",
  "email": "string",
  "password": "string",  // Consider hashing for security
  "favorites": [
    {
      "type": "string",  // Either "idiom" or "slang"
      "id": "ObjectId",
      "favoritedAt": "Date"
    }
  ],
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

### Example
```
{
  "_id": "60b6c1e8b4d3d8a1f4d6b8a4",
  "email": "johndoe@example.com",
  "password": "hashed_password",
  "favorites": [
    {
      "type": "idiom",
      "id": "60b6c1e8b4d3d8a1f4d6b8a6",
      "favoritedAt": "2024-07-30T12:00:00Z"
    },
    {
      "type": "slang",
      "id": "60b6c1e8b4d3d8a1f4d6b8a7",
      "favoritedAt": "2024-07-30T13:00:00Z"
    }
  ],
  "createdAt": "2024-07-01T12:00:00Z",
  "updatedAt": "2024-07-29T12:00:00Z"
}
```

## Idiom Document Model
```
{
  "_id": "ObjectId",
  "term": "string",
  "meaning": "string",
  "origin": "string",
  "exampleUse": "string",
  "equivalentInLanguage": "string",  // Optional, can be null
  "createdAt": "Date",
}
```

### Example of an English search if the user language is English
```
{
  "_id": "60b6c1e8b4d3d8a1f4d6b8a6",
  "term": "break the ice",
  "meaning": "To initiate conversation in a social setting.",
  "origin": "This phrase originated from the practice of breaking the ice in a river to allow boats to pass.",
  "exampleUse": "He told a joke to break the ice.",
  "equivalentInLanguage": "null",
  "createdAt": "2024-07-01T12:00:00Z",
}
```

### Example of an English search if the user language is Spanish
```
{
  "_id": "60b6c1e8b4d3d8a1f4d6b8a6",
  "term": "break the ice",
  "meaning": "Iniciar una conversación en un entorno social.",
  "origin": "Esta frase se originó en la práctica de romper el hielo en un río para permitir el paso de los barcos."
  "exampleUse": "He told a joke to break the ice.",
  "equivalentInLanguage": "romper el hielo",
  "createdAt": "2024-07-01T12:00:00Z",
}
```

## Slang Document Model
```
{
  "_id": "ObjectId",
  "term": "string",
  "meaning": "string",
  "origin": "string",
  "exampleUse": "string",
  "equivalentInLanguage": "string",  // Optional, can be null
  "createdAt": "Date",
}
```

### Example of an English search if the user language is English
```
{
  "_id": "64b7d3e4c6d3e2a1f8e2d7b6",
  "term": "lit",
  "meaning": "Something that is exciting, excellent, or fun.",
  "origin": "Popularized in the early 2010s through social media and music.",
  "exampleUse": "That party last night was so lit!",
  "equivalentInLanguage": null,
  "createdAt": "2024-07-30T12:00:00Z",
}
```

### Example of an English search if the user language is Spanish
```
{
  "_id": "64b7d3e4c6d3e2a1f8e2d7b6",
  "term": "lit",
  "meaning": "Algo que es emocionante, excelente o divertido.",
  "origin": "Popularizado a principios de la década de 2010 a través de las redes sociales y la música.",
  "exampleUse": "That party last night was so lit!",
  "equivalentInLanguage": chévere / guay,
  "createdAt": "2024-07-30T12:00:00Z",
}
```

## History Document Model
```
{
  "_id": "ObjectId",
  "userId": "ObjectId",
  "type": "string",  // Either "idiom" or "slang"
  "resultId": "ObjectId",  // References the specific idiom or slang document
  "fetchedAt": "Date"  // Timestamp when the result was fetched
}
```

### Example
```
{
  "_id": "60b6c1e8b4d3d8a1f4d6b8a9",
  "userId": "60b6c1e8b4d3d8a1f4d6b8a4",
  "type": "idiom",
  "resultId": "60b6c1e8b4d3d8a1f4d6b8a6",  // ID of the idiom or slang document
  "fetchedAt": "2024-07-30T12:05:00Z"
}
```
