# Props
```js
class Badge extends React.Component {
  render() {
    return (
      <div>
        <img src={this.props.img} />
        <h1>Name: {this.props.name}</h1>
        <h3>username: {this.props.username}</h3>
      </div>
    )
  }
}

ReactDOM.render(
  <Badge 
    name='Tyler McGinnis'
    username='tylermcginnis'
    img='https://avatars0.githubusercontent.com/u/2933430?v=3&s=460'/>,
  document.getElementById('app')
);
```
```js
var USER_DATA = {
  name: 'Tyler McGinnis',
  img: 'https://avatars0.githubusercontent.com/u/2933430?v=3&s=460',
  username: 'tylermcginnis'
}

class Badge extends React.Component {
  render() {
    return (
      <div>
        <img src={this.props.user.img} />
        <h1>Name: {this.props.user.name}</h1>
        <h3>username: {this.props.user.username}</h3>
      </div>
    )
  }
}

ReactDOM.render(
  <Badge user={USER_DATA}/>,
  document.getElementById('app')
);
```
# List
```js
class List extends React.Component {
  render() {
    // Render a list using the "friends" being passed in.
    
    return (
      <ul>
        {this.props.friends.map((friend) => (
          <li key={friend.id}>
            {friend.name}
          </li>
        ))}
      </ul>
    )
  }
}

ReactDOM.render(
  <List friends={[
    { id: 893, name: 'Mikenzi' },
    { id: 871, name: 'Cash' },
    { id: 982, name: 'Steven' },
    { id: 061, name: 'Kimmy' },
    { id: 117, name: 'Doug' }
  ]} />,
  document.getElementById('app')
);
```
```js
class List extends React.Component {
  render() {
    // Render a list using the "friends" being passed in.
    
    return (
      <ul>
        {this.props.friends.map((friend, index) => (
          <li key={index}>{friend}</li>
        ))}
      </ul>
    )
  }
}

ReactDOM.render(
  <List friends={[
    'Mikenzi',
    'Cash',
    'Steven',
    'Kimmy',
    'Doug'
  ]} />,
  document.getElementById('app')
);
```

# State
```js
class Container extends React.Component {
  constructor(props) {
    super(props)
    
    this.state = {
      mode: 'light'
    }
    
    this.handleLightMode = this.handleLightMode.bind(this)
    this.handleDarkMode = this.handleDarkMode.bind(this)
  }
  handleLightMode() {
    this.setState({ mode: 'light' })
  }
  handleDarkMode() {
    this.setState({ mode: 'dark' })
  }
  render() {
    const { mode } = this.state
    
    return (
      <div style={{
        height: '100%',
        background: mode === 'light' ? '#fff' : '#000'
      }}>
        {mode === 'light'
          ? <button onClick={this.handleDarkMode}>Dark Mode</button>
          : <button onClick={this.handleLightMode}>Light Mode</button>}
      </div>
    )
  }
}

ReactDOM.render(
  <Container />,
  document.getElementById('app')
);
```
```js
class Count extends React.Component {
  constructor(props) {
    super(props)
    
    this.state = {
      count: 0
    }
    
    this.increment = this.increment.bind(this)
    this.decrement = this.decrement.bind(this)
  }
  increment() {
    this.setState(({ count }) => {
      return {
        count: count + 1
      }
    })
  }
  decrement() {
    this.setState(({ count }) => {
      return {
        count: count - 1
      }
    })
  }
  render() {
    return (
      <div>
        <button onClick={this.decrement}>-</button>
        <span>{this.state.count}</span>
        <button onClick={this.increment}>+</button>
      </div>
    )
  }
}

ReactDOM.render(
  <Count />,
  document.getElementById('app')
);
```

# PropTypes
```js
class Badge extends React.Component {
  render() {
    const { authed, style, name, handle, img, addFriend } = this.props
    
    if (authed !== true) {
      return <p>You need to log in.</p>
    }
    
    return (
      <div style={style}>
        <img 
          style={{width: 200, borderRadius: '50%'}} 
          src={img} 
        /> 
        <h1 style={{margin: 5}}>{name}</h1>
        <h3 style={{margin: 5}}>@{handle}</h3>
        <button onClick={addFriend}>Add Friend</button>
      </div>
    )
  }
}

Badge.propTypes = {
  name: PropTypes.string.isRequired,
  handle: PropTypes.string.isRequired,
  img: PropTypes.string.isRequired,
  authed: PropTypes.bool,
  style: PropTypes.object,
  addFriend: PropTypes.func.isRequired
}

ReactDOM.render(
  <Badge 
    name='Tyler McGinnis'
    handle='tylermcginnis'
    img='https://avatars0.githubusercontent.com/u/2933430?v=3&s=460'
    authed={true}
    style={{
      width: 300,
      margin: '0 auto',
      border: '3px solid #000',
      padding: 10,
      borderRadius: 3,
      display: 'flex',
      flexDirection: 'column',
      alignItems: 'center'
    }}
    addFriend={() => alert('Added!')}
  />,
  document.getElementById('app')
);
```