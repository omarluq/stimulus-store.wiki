## Adding the createStore Hook
Purpose: The createStore hook is a valuable addition to our library that allows users to create and manage custom stores easily. It enhances the flexibility of our library by enabling users to create multiple stores for different data.

Design: Begin by defining the API and functionality of the createStore hook. Consider the parameters it should accept and the methods it should provide, such as set, subscribe, and unsubscribe.

Implementation: Implement the createStore function, modeling it after our existing Store class. Ensure that it returns a new store instance with the desired methods.

Export: Export the createStore function from our library so that users can import and use it in their controllers.

Documentation: Update our library's documentation to include detailed information about the createStore hook. Provide clear usage examples and use cases to guide users.

Testing: Write comprehensive unit tests to ensure the reliability and correctness of the createStore hook. Test various scenarios, including setting values, subscribing, unsubscribing, and error handling.

Examples: Create example code snippets and demos that showcase how the createStore hook can be used in different contexts. These examples will help users understand its practical applications.
