# oddball-code-challenge-repo-1765300954373-jean-frontend-mobile-engineer

# Coding Challenge

## Problem Description
Hi Chris! Welcome to your coding challenge for the Frontend Mobile Engineer position. This challenge is designed to test your skills at a junior level. You will be required to build a simple mobile application interface using React Native. 

## Requirements
- Create a mobile application that displays a list of items fetched from a local JSON file.
- Each item should be clickable, leading to a detail view that shows more information about the item.
- Implement basic styling to ensure the application is visually appealing.
- Ensure the application is responsive and works well on both Android and iOS devices.

## Technical Specifications  
- Use React Native for the mobile application.
- Components should be functional components using hooks.
- The application must be able to run on Expo.
- You should implement error handling for the data fetching.

## Starter Files

### File 1: App.js
```javascript
import React, { useEffect, useState } from 'react';
import { StyleSheet, Text, View, FlatList, TouchableOpacity } from 'react-native';

const App = () => {
  const [items, setItems] = useState([]);

  useEffect(() => {
    fetch('items.json')
      .then(response => response.json())
      .then(data => setItems(data.items))
      .catch(error => console.error('Error fetching items:', error));
  }, []);

  const renderItem = ({ item }) => (
    <TouchableOpacity style={styles.itemContainer}>
      <Text style={styles.itemTitle}>{item.title}</Text>
    </TouchableOpacity>
  );

  return (
    <View style={styles.container}>
      <FlatList
        data={items}
        renderItem={renderItem}
        keyExtractor={item => item.id}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#fff',
  },
  itemContainer: {
    padding: 15,
    marginVertical: 8,
    backgroundColor: '#f9c2ff',
  },
  itemTitle: {
    fontSize: 18,
  },
});

export default App;
```

### File 2: items.json  
```json
{
  "items": [
    { "id": "1", "title": "Item One", "description": "This is the first item." },
    { "id": "2", "title": "Item Two", "description": "This is the second item." },
    { "id": "3", "title": "Item Three", "description": "This is the third item." }
  ]
}
```

### File 3: DetailScreen.js  
```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';

const DetailScreen = ({ route }) => {
  const { item } = route.params; // Intentional bug here

  return (
    <View style={styles.container}>
      <Text style={styles.title}>{item.title}</Text>
      <Text style={styles.description}>{item.description}</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
  },
  description: {
    fontSize: 16,
  },
});

export default DetailScreen;
```

## Sample Data (if applicable)
No additional sample data is required as the data is provided in `items.json`.

## Evaluation Criteria
- Correctness: Does the application function as intended?
- Code Quality: Is the code clean, well-organized, and follows best practices?
- UI/UX: Is the application visually appealing and user-friendly?
- Error Handling: Are potential issues handled gracefully?

## Submission Instructions
Please submit your completed project as a ZIP file containing the `App.js`, `items.json`, and `DetailScreen.js`. Ensure all files are in the root directory of the ZIP file.