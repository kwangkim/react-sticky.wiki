```
import React, { Component } from 'react';
import ReactDOM from 'react-dom'
import logo from './logo.svg';
import './App.css';
import { StickyContainer, Sticky } from 'react-sticky';
class App extends Component {
  constructor(props){
    super(props);
    this.state={
      topoff:0
    };
  }
  componentDidMount() {
    // One possible fix...
    console.log("did");
    let containerheight = ReactDOM.findDOMNode(this.refs["stickycontainer"]).getBoundingClientRect().top;
    let lazyheight = this.refs["aref80"].getBoundingClientRect().top;
    let newtopoff = lazyheight-containerheight;
    console.log("container="+containerheight);
    console.log("lazy="+lazyheight);
    console.log("newtopoff="+newtopoff);
    if (this.state.topoff !== newtopoff ) {
      this.setState({ topoff : newtopoff});
    }
  }
  render() {
    console.log("render");
    console.log(Date().toLocaleString());
    // http://stackoverflow.com/a/29629588
    var loop1 = [...Array(200)].map( (x,i)=> <span key={i} ref={"aref"+i}>{i}-Hello world.<br/></span> );
    var loop2 = [...Array(200)].map( (x,i)=> <span key={i} ref={"bref"+i}>{i}-Bye.<br/></span> );
    return (
      <div>
        <center>
          <img src={"http://smashingboxes.com/media/W1siZiIsIjIwMTUvMTAvMjAvMTAvNDQvNTMvNjk3L1JlYWN0XzEuMC5wbmciXV0/React%201.0.png?sha=886b9b43c826ec79"}  alt="logo" />
        </center> 
        <StickyContainer ref="stickycontainer" >
          <div className="App">
            <Sticky topOffset={this.state.topoff}>
              <div className="App-header">
                <img src={logo} className="App-logo" alt="logo" />
                <h2>Welcome to React</h2>
              </div>
            </Sticky>
            <div>
              <p className="App-intro">
                {loop1}
              </p>
            </div>
          </div>
        </StickyContainer>
        <p className="App-intro">
          {loop2}
        </p>

      </div>
    );
  }
}

export default App;
```