```jsx
import React, { Component } from 'react';

class Storage extends Component {

    setData = () => {
        let obj = {name: "Anmol", age: "24", email: "anmolsukki94@gmail.com"}
        localStorage.setItem("myData", JSON.stringify(obj))
    }

    getData = () => {
        let data = localStorage.getItem("myData")
        data = JSON.parse(data)
        console.log(data.name)
    }

    render() {
        return (
            <div>
                <button onClick={() => this.setState()}>Set Data</button>
                <button onClick={() => this.getData()}>Set Data</button>
            </div>
        )
    }
}

export default Storage;
```