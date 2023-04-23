******1) Explain what the simple List component does.******
React Lists
Lists are used to display data in an ordered format and mainly used to display menus on websites. In React, Lists can be created in a similar way as we create lists in JavaScript.In React.js, the simple List component is typically created using the ul (unordered list) and li (list item) HTML elements. It can be used to create dynamic and interactive lists by using state and props to manage the data being displayed.

The simple List component in React.js can be customized by applying CSS styling and by passing different props to modify its behavior. For example, you can pass a prop to make the list items selectable or add a search bar to filter the list items based on user input.

Overall, the simple List component in React.js provides an easy and efficient way to display data in a structured format, and it is a fundamental building block for many web applications.


******2)What problems / warnings are there with code?******
exchange position setSelectedIndex and selectedIndex variables in the useState hook.
  const [selectedIndex, setSelectedIndex] = useState(0);
  
In WrappedSingleListItem, the onClick event is not passed correctly. It should be onClick={() => onClickHandler(index)} instead of 
    onClick={onClickHandler(index)}. To pass a parameter in a function in the 'onClick' event the attribute should be returned by an arrow function.
            onClick={()=>onClickHandler(index)}

Index and isSelected should also be required
    WrappedSingleListItem.propTypes = {
    index: PropTypes.number.isRequired,
    isSelected: PropTypes.bool.isRequired,
    onClickHandler: PropTypes.func.isRequired,
    text: PropTypes.string.isRequired,
    };


isSelected prop should pass a boolean value
    isSelected={index === selectedIndex}


Each child in a list should have a unique "key" prop. In WrappedListComponent, the key prop is missing in the SingleListItem component. This can lead to performance issues when rendering large lists.
    <ul style={{ textAlign: 'left' }}>
        {
            items && items.map((item, index) => (
                <SingleListItem
                key={index}
                onClickHandler={() => handleClick(index)}
                text={item.text}
                index={index}
                isSelected={index === selectedIndex}
                />
            ))
        }
        </ul>


Syntax error :- 'array' should be 'arrayOf' and 'shapeOf' should be shape.
    WrappedListComponent.propTypes = {
    items: PropTypes.arrayOf(PropTypes.shape({
        text: PropTypes.string.isRequired,
    })).isRequired,
    };


The default value for items in WrappedListComponent should not be null . It should be :-
    WrappedListComponent.defaultProps = {
    items:  [
        { text: "vishnu"},
        { text: "vinay"},
        {text:"12017556"},
        {text:"B.Tech CSE"}
        ],
    };

********3 Ques)Please fix, optimize, and/or modify the component as much as you think is necessary.********
import React, { useState, useEffect, memo } from 'react';
import './App.css'
import PropTypes from 'prop-types';

// Single List Item
const WrappedSingleListItem = ({
  index,
  isSelected,
  onClickHandler,
  text,
}) => {
  return (
    <li
      className='modify'
      style={{ backgroundColor: isSelected ? 'green' : 'red'}}
      onClick={()=>onClickHandler(index)}
    >
      {text}
    </li>
  );
};

WrappedSingleListItem.propTypes = {
  index: PropTypes.number.isRequired,
  isSelected: PropTypes.bool.isRequired,
  onClickHandler: PropTypes.func.isRequired,
  text: PropTypes.string.isRequired,
};

const SingleListItem = memo(WrappedSingleListItem);

// List Component
const WrappedListComponent = ({
  items
}) => {
  const [selectedIndex, setSelectedIndex] = useState(0);

  useEffect(() => {
    setSelectedIndex(0);
  }, [items]);

  const handleClick = index => {
    setSelectedIndex(index);
  };

  return (
    <ul style={{ textAlign: 'left' }}>
      {
        items && items.map((item, index) => (
            <SingleListItem
              key={index}
              onClickHandler={() => handleClick(index)}
              text={item.text}
              index={index}
              isSelected={index === selectedIndex}
            />
          ))
      }
    </ul>
  )
};

WrappedListComponent.propTypes = {
  items: PropTypes.arrayOf(PropTypes.shape({
    text: PropTypes.string.isRequired,
  })),
};

WrappedListComponent.defaultProps = {
  items:  [
    { text: "vishnu"},
    { text: "vinay"},
    {text:"12017556"},
    {text:"B.Tech CSE "}
    ],
};

const List = memo(WrappedListComponent);

export default List;
