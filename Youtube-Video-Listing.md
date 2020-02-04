```jsx
import React from "react";
import axios from "axios";

const APIKEY = "AIzaSyDR2s4ipmlznthSas1HSZNf6dwU7R7FrG4"
const ChannelID = "UCblDw1QEzTOL2CFO_BeV3Sw"
const result = 10
var finalURL = `https://www.googleapis.com/youtube/v3/search?key=${APIKEY}&channelId=${ChannelID}&part=snippet,id&order=date&maxResults=${result}` 

class YoutUbes extends React.Component {
    constructor (props) {
        super(props)
        this.state = {
            resultYt: []
        }
    }

    VideoListing = () => {
        axios.get(finalURL)
        .then((response) => {
            const resultYt = response.data.items.map(obj => "https://www.youtube.com/embed/"+obj.id.videoId)
            this.setState({
                resultYt
            })
        })
        .catch((error) => {
            console.error(error);
        });
    }

    componentDidMount = () => {
        this.VideoListing()
    }

    render () {
        return (
            <div>
                <div className="row">
                    {this.state.resultYt.map((link ,i ) => {
                        return (
                            <div className="col-xl-4 col-lg-4 col-md-4 col-sm-6 col-12" key={i}>
                                <div className="card">
                                <iframe width="560" height="315" src={link} title="reactjs" frameBorder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowFullScreen></iframe>
                                </div>
                            </div>
                        )
                    })}
                </div>
            </div>
        )
    }
}
export default YoutUbes;
```