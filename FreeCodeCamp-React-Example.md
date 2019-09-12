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