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