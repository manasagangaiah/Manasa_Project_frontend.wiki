# 1. Explain what the simple List component does
The simple List component renders a list of items, each with a text and an optionally selected state. Whenever we click an item, it is selected and its background color turns to green color. The previously selected item gets deselected and its background color again changes as red.Each item in the list is represented by a list item (li>), which is shown by the List component. Each item in the array of items that the component accepts as a parameter is an object with a text property. A memoized variant of the List component is the WrappedListComponent. Using the state hook, it initializes the state-selected index to null. Additionally, when the items prop changes, the selectedIndex is reset to null using the use effect hook. When a list item is clicked, the handleClick function modifies the selected index state.A list of SingleListItem components is then created by mapping the items across arrays. The WrappedSingleListItem component, which receives the four properties index, isSelected, onClickHandler, and text, is memoized to create the SingleListItem component. Based on whether or not the list item is currently selected, the isSelected parameter chooses the background colour for that item. When a list item is clicked, the onClickHandler prop, a callback function, is triggered, and it modifies the selectedIndex state.The WrappedListComponent is memoized before being exported as the List component. The props supplied to the components are verified using the propTypes and defaultProps attributes, which also provide default values as necessary.

___`* `___






