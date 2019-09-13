[Tuto link](https://learn.freecodecamp.org/front-end-libraries/react/)
## Update state
```jsx
class MyComponent extends React.Component {
  constructor(props){
    super(props);
    this.state = {
      count : 0
    }
    this.addCarrot = this.addCarrot.bind(this);
    this.removeCarrot = this.removeCarrot.bind(this);
  }
addCarrot(){
  this.setState({
    count : this.state.count +1
  })
}
removeCarrot(){
  this.setState({
    count : this.state.count -1
  })
}
  render(){
    return(
      <div>
        <button onClick={this.addCarrot}>Add carrot</button>
        <button onClick={this.removeCarrot}>Remove carrot</button>

        <h3>Now, 33 has {this.state.count} carrots</h3>
      </div>
    )
  }
}
```

## Handle event
```jsx
class MyForm extends React.Component {
    constructor(props) {
        super(props);
        this.state = {
            input: '',
            submit: ''
        };
        this.handleChange = this.handleChange.bind(this);
        this.handleSubmit = this.handleSubmit.bind(this);
    }
    handleChange(event) {
        this.setState({
            input: event.target.value
        });
    }
    handleSubmit(event) {
        event.preventDefault()
        this.setState({
            input: '',
            submit: this.state.input
        });
    }
    render() {
        return (
            <div>
              <form onSubmit={this.handleSubmit}>
                <h1>{this.state.submit}</h1>
                <input onChange={this.handleChange} value={this.state.input}></input>
                <button type='submit'>Submit!</button>
              </form>
            </div>
            );
        }
    };
```
HandleXX est une méthode qui appartient à la classe, il n'appartient pas au state d'où le `this.haddleClick`
State est une state qui appartient à la classe

## Pass State as Props to Child Components
```jsx
class MyApp extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'CamperBot'
    }
  }
  render() {
    return (
       <div>
         <Navbar name={this.state.name} />
       </div>
    );
  }
};

class Navbar extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
    <div>
      <h1>Hello, my name is: {this.props.name} </h1>
    </div>
    );
  }
};
```
## Condition display
```jsx
//if/else
//function ternary
condition ? true : false
//just true
{this.state.display && <h1>Displayed!</h1>}
```

## Adding style and example of advanced ternary
```jsx

const inputStyle = {
  width: 235,
  margin: 5
}

class CheckUserAge extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      input:'',
      userAge:''
    }
    this.submit = this.submit.bind(this);
    this.handleChange = this.handleChange.bind(this);
  }
  handleChange(e) {
    this.setState({
      input: e.target.value,
      userAge: ''
    });
  }
  submit() {
    this.setState({
      userAge: this.state.input
    });
  }
  render() {
    const buttonOne = <button onClick={this.submit}>Submit</button>;
    const buttonTwo = <button>You May Enter</button>;
    const buttonThree = <button>You Shall Not Pass</button>;
    return (
      <div>
        <h3>Enter Your Age to Continue</h3>
        <input
          style={inputStyle}
          type="number"
          value={this.state.input}
          onChange={this.handleChange} /><br />
            {(this.state.userAge >= 18) ? buttonTwo : (this.state.userAge== '')? buttonOne: buttonThree}
      </div>
    );
  }
};
```

## map() filter()
```jsx
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      users: [
        {
          username: 'Jeff',
          online: true
        },
        {
          username: 'Alan',
          online: false
        },
        {
          username: 'Mary',
          online: true
        }
      ]
    }
  }
  render() {
    const usersOnline = this.state.users.filter(i=>i.online ==true)
    const renderOnline = usersOnline.map((i) => <li key={i.username}>{i.username}</li>)
    return (
       <div>
         <h1>Current Online Users:</h1>
         <ul>
           {renderOnline}
         </ul>
       </div>
    );
  }
};
```
## Mini Todo
```jsx
const textAreaStyles = {
  width: 235,
  margin: 5
};

class MyToDoList extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      userInput: '',
      toDoList: []
    }
    this.handleSubmit = this.handleSubmit.bind(this);
    this.handleChange = this.handleChange.bind(this);
  }
  handleSubmit() {
    const itemsArray = this.state.userInput.split(',');
    this.setState({
      toDoList: itemsArray
    });
  }
  handleChange(e) {
    this.setState({
      userInput: e.target.value
    });
  }
  render() {
    const items = this.state.toDoList.map(i => <li key={i}>{i}</li>); 
    return (
      <div>
        <textarea
          onChange={this.handleChange}
          value={this.state.userInput}
          style={textAreaStyles}
          placeholder="Separate Items With Commas" /><br />
        <button onClick={this.handleSubmit}>Create List</button>
        <h1>My "To Do" List:</h1>
        <ul>
          {items}
        </ul>
      </div>
    );
  }
};
```