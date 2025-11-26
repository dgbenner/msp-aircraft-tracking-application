# MSP + Global Flight Tracker Application

Hybrid aircraft tracking application combining local ADS-B receiver data with global API coverage.

## Overview

This project creates a custom flight tracking interface that leverages both hardware-based local reception and cloud-based global data. By combining a locally hosted ADS-B receiver (100-250 mile radius) with the Airplanes.live API, the best of both worlds: real-time local detail with global context.

## Architecture

### Data Sources

**Local Receiver (Primary)**
- Real-time aircraft data from your own ADS-B receiver
- Updates every second
- 100-250 mile radius around Minneapolis
- High detail, no rate limits
- Direct connection to Raspberry Pi running PiAware/dump1090

**Airplanes.live API (Secondary)**
- Global aircraft coverage beyond local range
- Free tier: 400 requests per day
- Refresh every 2-4 minutes to stay within limits
- Fills in coverage gaps and provides distant aircraft context

### System Components

```
┌─────────────────────────────────────────────┐
│         Frontend (Web Interface)            │
│  - Interactive map display                  │
│  - Real-time aircraft updates               │
│  - Custom filtering and controls            │
│  - Responsive design (mobile/desktop/TV)    │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Backend Server (Spare Mac)          │
│  - Aggregates data from both sources        │
│  - Manages API rate limiting                │
│  - Processes and filters aircraft data      │
│  - Serves data to frontend                  │
└──────────────────┬──────────────────────────┘
                   │
         ┌─────────┴─────────┐
         │                   │
┌────────▼────────┐   ┌──────▼──────────────┐
│ Local Receiver  │   │ Airplanes.live API  │
│ (Raspberry Pi)  │   │ (Cloud Service)     │
│ - Real-time     │   │ - Global coverage   │
│ - Local range   │   │ - Rate limited      │
└─────────────────┘   └─────────────────────┘
```

## Features

### Core Functionality
- Real-time aircraft tracking within 250 miles
- Global flight context from API
- Visual distinction between local and API data
- Automatic data source switching based on range
- Smooth updates without flickering

### Potential Enhancements
- Altitude-based filtering
- Aircraft type identification
- Airport approach/departure tracking
- Historical flight path recording
- Custom alerting (military aircraft, specific airlines, etc.)
- Weather overlay integration
- Voice/text commands via LLM integration
- Multi-user viewing support

## Technology Stack

### Backend
**Language**: Python or Node.js
**Framework**: Flask/FastAPI (Python) or Express (Node.js)
**Key Libraries**:
- HTTP client for API requests
- Socket connection for Pi data stream
- WebSocket for real-time frontend updates
- Rate limiting middleware

### Frontend
**Core**: HTML, CSS, JavaScript
**Mapping**: Leaflet.js or Mapbox
**Real-time Updates**: WebSocket or Server-Sent Events
**Responsive Design**: Tailwind CSS or similar

### Infrastructure
**Server**: Spare Mac running 24/7
**Database**: SQLite for logging (optional)
**Network**: Local area network
**Access**: Web browser on any device

## API Rate Limiting Strategy

### Free Tier Allocation (400 calls/day)

**Conservative approach (daytime only):**
- Active hours: 6 AM - 10 PM (16 hours)
- 400 calls ÷ 16 hours = 25 calls/hour
- Refresh every 2.4 minutes

**24-hour approach:**
- 400 calls ÷ 24 hours = 16.7 calls/hour
- Refresh every 3.6 minutes

**Optimized approach:**
- Use API only for aircraft beyond local receiver range
- Refresh rate varies based on activity
- Cache results to minimize redundant calls

### Upgrading Access
- Contribute data by feeding your receiver to Airplanes.live
- Increases API limits significantly (1000+ calls/day)
- Supports the community network

## Data Flow

### Local Receiver Stream
```
Aircraft → Antenna → RTL-SDR → Raspberry Pi → dump1090
→ Beast/SBS-1 format on port 30005/30003
→ Backend connects and parses continuously
→ Processes into standard format
→ Sends to frontend via WebSocket
```

### API Data Flow
```
Backend timer triggers every N minutes
→ Request to api.airplanes.live/v2/point/LAT/LON/RADIUS
→ Receives JSON response with aircraft array
→ Filters out aircraft already in local data
→ Processes into standard format
→ Sends to frontend via WebSocket
```

## Setup Instructions

### Prerequisites
- MSP Aircraft Tracking receiver running (see hardware repo)
- Spare Mac or server for backend
- Modern web browser for frontend

### Backend Setup

1. **Clone repository**
```bash
git clone [your-repo-url]
cd minneapolis-flight-tracker
```

2. **Install dependencies**
```bash
# Python example
pip install flask flask-socketio requests python-socketio

# Node.js example
npm install express socket.io axios
```

3. **Configure settings**
```bash
cp config.example.json config.json
# Edit config.json with:
# - Raspberry Pi IP address and port
# - Your coordinates (for API queries)
# - API refresh interval
# - Port for web server
```

4. **Run backend server**
```bash
# Python
python server.py

# Node.js
node server.js
```

### Frontend Access

Open browser and navigate to:
```
http://[mac-ip]:3000
```

Works on:
- Desktop/laptop browsers
- Mobile devices
- Apple TV browser
- Any device on your local network

## Configuration

### config.json Example
```json
{
  "local_receiver": {
    "host": "192.168.1.50",
    "port": 30005,
    "format": "beast"
  },
  "api": {
    "provider": "airplanes.live",
    "base_url": "http://api.airplanes.live/v2",
    "refresh_interval": 180,
    "max_calls_per_day": 400
  },
  "location": {
    "latitude": 44.8831,
    "longitude": -93.2289,
    "radius_miles": 250
  },
  "server": {
    "port": 3000,
    "host": "0.0.0.0"
  },
  "display": {
    "local_color": "#00ff00",
    "api_color": "#888888",
    "refresh_rate_ms": 1000
  }
}
```

## Usage

### Basic Operation

1. Start backend server
2. Backend automatically connects to local receiver
3. Backend queries API on schedule
4. Open frontend in browser
5. View real-time aircraft on map

### Visual Indicators

**Green markers**: Aircraft received directly from your receiver
- Real-time position updates
- High accuracy
- Full detail available

**Gray markers**: Aircraft from Airplanes.live API
- Updated every few minutes
- Beyond local receiver range
- Basic information

### Filtering Options

- Show only local receiver data
- Show only API data
- Show aircraft below X altitude
- Show specific aircraft types
- Show within X miles of location

## Future Enhancements

### Phase 1: Core Functionality
- [x] Connect to local receiver
- [ ] Integrate Airplanes.live API
- [ ] Real-time map display
- [ ] Basic filtering

### Phase 2: Advanced Features
- [ ] Historical flight logging
- [ ] Custom alerting system
- [ ] Aircraft detail popup
- [ ] Route prediction
- [ ] Statistics dashboard

### Phase 3: Intelligence Layer
- [ ] LLM integration for natural language queries
- [ ] Voice command interface
- [ ] Automated interesting flight detection
- [ ] Pattern recognition (unusual routes, etc.)
- [ ] Conversational flight information

### Phase 4: Expansion
- [ ] Multiple receiver support
- [ ] Weather data integration
- [ ] Airport information overlay
- [ ] Mobile app version
- [ ] Share view with friends/family

## LLM Integration Ideas

**Natural language queries:**
- "Show me all planes landing at MSP"
- "What military aircraft are nearby?"
- "Alert me when a 747 passes over"
- "How busy is the airspace right now?"

**Voice control:**
- "Zoom to MSP airport"
- "Filter planes below 10,000 feet"
- "What's that plane overhead?"

**Intelligent analysis:**
- Automatic identification of interesting flights
- Pattern detection (unusual routes, rare aircraft)
- Conversational explanations of flight data
- Predictive alerts based on patterns

## Performance Considerations

### Local Network
- Backend and Pi on same network for low latency
- WebSocket connections for efficient real-time updates
- Minimal bandwidth usage

### API Usage
- Intelligent caching to reduce redundant calls
- Rate limiting enforcement
- Exponential backoff on errors
- Only query for coverage gaps

### Frontend Optimization
- Canvas-based rendering for many aircraft
- Efficient marker updates (no full redraws)
- Lazy loading of aircraft details
- Responsive to various screen sizes

## Data Privacy

**Local data:**
- Stays on your network
- No external sharing unless you opt-in
- Full control over retention

**API data:**
- Subject to Airplanes.live terms of use
- Non-commercial use only
- Attribution required for public display

**Contributing data:**
- Optional - you control what you share
- Benefits the aviation community
- Increases your API limits

## Troubleshooting

**No local receiver data:**
- Verify Pi is running and accessible
- Check IP address and port in config
- Ensure dump1090 is outputting data
- Test connection: `telnet [pi-ip] 30005`

**API not responding:**
- Check internet connectivity
- Verify API endpoint is accessible
- Review rate limiting (may be over daily quota)
- Check Airplanes.live status

**Slow performance:**
- Reduce frontend refresh rate
- Limit number of visible aircraft
- Check network congestion
- Optimize marker rendering

**Missing aircraft:**
- Local data may have coverage gaps
- API has update delay (2-4 minutes)
- Some aircraft don't broadcast ADS-B
- Military may operate with transponders off

## Resources

- **Airplanes.live API**: https://airplanes.live/api-guide/
- **MSP Receiver Hardware**: [link to your hardware repo]
- **Leaflet.js Documentation**: https://leafletjs.com/
- **WebSocket Guide**: https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

## Contributing

This is a personal project, but ideas and suggestions are welcome:
- Open issues for bugs or feature requests
- Share interesting use cases
- Contribute code improvements

## License

Personal project - code provided as-is for educational purposes.

## Acknowledgments

- Airplanes.live community for API access
- ADS-B receiver volunteers worldwide
- Open source mapping libraries
- Aviation enthusiast community

---

*Last updated: November 2024*
