import React, { useState, useEffect, memo } from 'react';
import PropTypes from 'prop-types';

// Single List Item component
const WrappedSingleListItem = ({
  index,              // Index of the item in the list
  isSelected,        // Flag indicating whether the item is selected
  onClickHandler,    // Handler function to call when item is clicked
  text,              // Text content of the item
}) => {
  // Render the list item with the appropriate background color and click handler
  return (
    <li
      style={{ backgroundColor: isSelected ? 'green' : 'red'}}
      onClick={() => onClickHandler(index)}  // Call the click handler with the index when the item is clicked
    >
      {text}
    </li>
  );
};

WrappedSingleListItem.propTypes = {
  index: PropTypes.number,
  isSelected: PropTypes.bool,
  onClickHandler: PropTypes.func.isRequired,
  text: PropTypes.string.isRequired,
};

const SingleListItem = memo(WrappedSingleListItem);

// List component
const WrappedListComponent = ({
  items = [],       // Array of items to display in the list, defaults to an empty array
}) => {
  const [selectedIndex, setSelectedIndex] = useState(undefined);  // State variable to track the index of the selected item

  // Reset the selected index when the list items change
  useEffect(() => {
    setSelectedIndex(undefined);
  }, [items]);

  // Handler function to call when a list item is clicked
  const handleClick = index => {
    setSelectedIndex(index === selectedIndex ? undefined : index);  // Toggle the selected index between the clicked index and undefined
  };

  // Render the list with each item wrapped in the SingleListItem component
  return (
    <ul style={{ textAlign: 'left' }}>
      {items.map((item, index) => (
        <SingleListItem
          onClickHandler={() => handleClick(index)}   // Pass the click handler function to the SingleListItem component
          text={item.text}
          index={index}
          isSelected={index === selectedIndex}         // Check whether this item's index matches the selected index
          key={index}                                  // Set a unique key for the list item
        />
      ))}
    </ul>
  );
};

WrappedListComponent.propTypes = {
  items: PropTypes.arrayOf(PropTypes.shape({
    text: PropTypes.string.isRequired,
  })),
};

// Memoize the List component to improve performance
const List = memo(WrappedListComponent);

export default List;







TOOLS
# Node.js - a JavaScript runtime that allows us to run JavaScript on the server side and use packages from the npm registry.
NPM (Node Package Manager) - a package manager that allows you to download and install packages from the npm registry.
Create React App - a command-line tool that scaffolds a new React project with a basic file structure and configuration.

                        npm install react

# Code editor - integrated development environment (IDE) Visual Studio Code.
# Web browser - chrome.
# To run the React component, to install Node.js and NPM, create a new React project using Create React App, and then we can write code in a code editor. I have installed the required packages, This would open a web browser and show your React component.
                          npm install react

# PropTypes - I have installed the PropTypes library, which is used for type-checking the props passed to the React components. i was used 
the following command:
                          npm install prop-types

# Bundler - To bundle and run the code, I have used can use any of the popular bundlers like webpack,to Create React App (CRA) to bundle and run the code. To install it, run the following command:
                          npm install -g create-react-app
                    create-react-app my-app
 # to start the server     
                            npm start








