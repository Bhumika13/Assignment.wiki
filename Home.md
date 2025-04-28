1.	Async Programming & Event Loop

function createRateLimitedScheduler(N) {
  const executionTimestamps = []; // tracks the last N execution timestamps
  const taskQueue = []; // queue of tasks waiting to be executed

  // helper to clean up timestamps older than 1 second
  function cleanupTimestamps() {
    const now = Date.now();
    while (executionTimestamps.length > 0 && now - executionTimestamps[0] >= 1000) {
      executionTimestamps.shift();
    }
  }

  // Process the queue and execute as per rate limit
  async function processQueue() {
    if (taskQueue.length === 0) return;

    cleanupTimestamps();

    // If we're under the limit, execute next
    if (executionTimestamps.length < N) {
      const { fn, resolve } = taskQueue.shift();
      executionTimestamps.push(Date.now());

      // fn may be async — wrap in a Promise.resolve
      Promise.resolve().then(fn).then(resolve);

      // Continue processing
      processQueue();
    } else {
      // Wait a little before retrying (micro-batching)
      setTimeout(processQueue, 10);
    }
  }

  // Schedule function to run after delay, respecting the rate limit
  function schedule(fn, delay) {
    return new Promise((resolve) => {
      setTimeout(() => {
        taskQueue.push({ fn, resolve });
        processQueue();
      }, delay);
    });
  }

  return schedule;
}

1.2 Required Keys Utility Type
type User = {
  id: number;
  name?: string;
  email: string;
};

function validateRequiredFields<T>(obj: T, keys: (keyof T)[]) {
  const missingKeys = keys.filter((key) => obj[key] === undefined);
  if (missingKeys.length > 0) {
    throw new Error(`Missing required field(s): ${missingKeys.join(", ")}`);
  }
}

const user: User = { id: 1, email: 'john@example.com' };

try {
  validateRequiredFields(user, ['id', 'email']);
  console.log("All required fields are present");
} catch (error) {
  console.error(error.message); // Logs: Missing required field(s): email
}
1.3	Function Composition & Closures
// Compose function
function compose(fns) {
  return async function (input) {
    let result = input;
    for (const fn of fns) {
      result = await fn(result);
    }
    return result;
  };
}

// Sample functions
const increment = (n) => n + 1;
const square = (n) => n * n;
const asyncDouble = async (n) => {
  await new Promise((r) => setTimeout(r, 200));
  return n * 2;
};

// Compose and run
const processNumber = compose([increment, square, asyncDouble]);

processNumber(2).then(console.log); 
// Output after delay: 18


2.	Angular:
1.1	Parent Component
The parent component will pass an input to the child, which triggers the change detection in the child.
import { Component } from '@angular/core';

@Component({
  selector: 'app-parent',
  template: `
    <button (click)="toggle()">Toggle Child Value</button>
    <app-child [childValue]="value"></app-child>
  `
})
export class ParentComponent {
  value = 0;

  toggle() {
    this.value = this.value === 0 ? 1 : 0;  // Toggle between 0 and 1
  }
}
1.2	Child Component with OnPush
import { Component, Input, ChangeDetectionStrategy, OnChanges, SimpleChanges } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `<p>Child Value: {{ childValue }}</p>`,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ChildComponent implements OnChanges {
  @Input() childValue: number = 0;

  ngOnChanges(changes: SimpleChanges): void {
    console.log('ngOnChanges triggered in ChildComponent:', changes);
  }
}

1.3	Track and Log Change Detection
import { Component, Input, ChangeDetectionStrategy, OnChanges, SimpleChanges, DoCheck } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `<p>Child Value: {{ childValue }}</p>`,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ChildComponent implements OnChanges, DoCheck {
  @Input() childValue: number = 0;

  ngOnChanges(changes: SimpleChanges): void {
    console.log('ngOnChanges triggered in ChildComponent:', changes);
  }

  ngDoCheck() {
    console.log('Change Detection Ran in ChildComponent');
  }
}

1.4	Optimizing Unnecessary Renders using trackBy, Pure Pipes & Input Immutability
@Component({
  selector: 'app-parent',
  template: `
    <ul>
      <li *ngFor="let item of items; trackBy: trackByFn">{{ item.name }}</li>
    </ul>
  `
})
export class ParentComponent {
  items = [{ id: 1, name: 'Item 1' }, { id: 2, name: 'Item 2' }];
  
  trackByFn(index: number, item: any) {
    return item.id;  // Track by item id
  }
}

// Pure pipes:
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'currencyFormat',
  pure: true
})
export class CurrencyPipe implements PipeTransform {
  transform(value: number): string {
    return `$${value.toFixed(2)}`;
  }
}

2.2 NgRx (or NGXS) State Handling for Shopping Cart
1.1 Actions:

import { createAction, props } from '@ngrx/store';

export const addItem = createAction(
  '[Cart] Add Item',
  props<{ item: { id: number, name: string, price: number } }>()
);

export const removeItem = createAction(
  '[Cart] Remove Item',
  props<{ itemId: number }>()
);

export const updateItem = createAction(
  '[Cart] Update Item',
  props<{ item: { id: number, name: string, price: number } }>()
);

1.2 Reducers
import { createReducer, on } from '@ngrx/store';
import { addItem, removeItem, updateItem } from './cart.actions';

export interface CartState {
  items: { id: number, name: string, price: number }[];
}

export const initialState: CartState = {
  items: []
};

export const cartReducer = createReducer(
  initialState,
  on(addItem, (state, { item }) => ({
    ...state,
    items: [...state.items, item]
  })),
  on(removeItem, (state, { itemId }) => ({
    ...state,
    items: state.items.filter(item => item.id !== itemId)
  })),
  on(updateItem, (state, { item }) => ({
    ...state,
    items: state.items.map(i => i.id === item.id ? item : i)
  }))
);

1.3 Selectors
import { createSelector } from '@ngrx/store';

export const selectCartState = (state: any) => state.cart;

export const selectCartItems = createSelector(
  selectCartState,
  (state: CartState) => state.items
);

export const selectTotalPrice = createSelector(
  selectCartItems,
  (items) => items.reduce((total, item) => total + item.price, 0)
);

export const selectItemCount = createSelector(
  selectCartItems,
  (items) => items.length
);
1.4 Persist the Cart State to localStorage
import { MetaReducer } from '@ngrx/store';

export function localStorageMetaReducer(reducer) {
  return function (state, action) {
    const newState = reducer(state, action);
    localStorage.setItem('cart', JSON.stringify(newState));
    return newState;
  };
}

export const metaReducers: MetaReducer<any>[] = [localStorageMetaReducer];

1.5	Lazy-loaded Modules with Isolated State
import { NgModule } from '@angular/core';
import { StoreModule } from '@ngrx/store';
import { cartReducer } from './cart.reducer';

@NgModule({
  imports: [
    StoreModule.forFeature('cart', cartReducer)
  ]
})
export class CartModule {}
 
3.1 Custom Hooks & useMemo/useCallback
import { useState, useEffect, useMemo, useCallback } from 'react';

const cache = new Map(); // Memory cache to store fetched results

// Custom Hook: useFetchWithCache
const useFetchWithCache = (url) => {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);

  // Memoizing the fetch logic to avoid re-fetching for the same URL
  const fetchData = useCallback(async (url) => {
    if (cache.has(url)) {
      // If cached data exists, use it
      setData(cache.get(url));
    } else {
      try {
        const response = await fetch(url);
        const result = await response.json();
        cache.set(url, result); // Cache the result for future requests
        setData(result);
      } catch (err) {
        setError(err.message);
      }
    }
  }, []);

  // Effect hook to trigger fetch on URL change
  useEffect(() => {
    fetchData(url);
  }, [url, fetchData]);

  return { data, error };
};

// Example usage of the hook
const ExampleComponent = () => {
  const { data, error } = useFetchWithCache('https://api.example.com/data');

  if (error) return <div>Error: {error}</div>;
  if (!data) return <div>Loading...</div>;

  return <div>{JSON.stringify(data)}</div>;
};

export default ExampleComponent;

3.2 Performance Optimization & Virtualized Lists
import React, { useState } from 'react';

const ListWithoutVirtualization = () => {
  const items = new Array(10000).fill(null).map((_, idx) => `Item ${idx + 1}`);
  return (
    <ul>
      {items.map((item, idx) => (
        <li key={idx}>{item}</li>
      ))}
    </ul>
  );
};

export default ListWithoutVirtualization;

3.	After Optimization (Using react-window for Virtualization)
import React from 'react';
import { FixedSizeList as List } from 'react-window';

const VirtualizedList = () => {
  const items = new Array(10000).fill(null).map((_, idx) => `Item ${idx + 1}`);

  const Row = ({ index, style }) => (
    <div style={style}>{items[index]}</div>
  );

  return (
    <List
      height={400}
      itemCount={items.length}
      itemSize={35} // Height of each item
      width={300}
    >
      {Row}
    </List>
  );
};

export default VirtualizedList;

4.	Optimize Renders with React.memo and useCallback
import React, { memo } from 'react';

const Row = memo(({ index, style, items }) => {
  return <div style={style}>{items[index]}</div>;
});

const VirtualizedList = () => {
  const items = new Array(10000).fill(null).map((_, idx) => `Item ${idx + 1}`);

  return (
    <List
      height={400}
      itemCount={items.length}
      itemSize={35}
      width={300}
    >
      {({ index, style }) => <Row index={index} style={style} items={items} />}
    </List>
  );
};

export default VirtualizedList;

5.	Higher-Order Components (HoC)
import React, { Component } from 'react';

// ErrorBoundary Component
class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null, info: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    this.setState({ error, info });
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <button onClick={() => this.setState({ hasError: false })}>Retry</button>
        </div>
      );
    }
    return this.props.children;
  }
}

// Higher-Order Component that wraps a component with ErrorBoundary
const withErrorBoundary = (WrappedComponent) => {
  return (props) => (
    <ErrorBoundary>
      <WrappedComponent {...props} />
    </ErrorBoundary>
  );
};

// Example usage
const FaultyComponent = () => {
  throw new Error('Test Error');
  return <div>This will not render</div>;
};

const FaultyComponentWithErrorBoundary = withErrorBoundary(FaultyComponent);

const App = () => (
  <div>
    <FaultyComponentWithErrorBoundary />
  </div>
);

export default App;
