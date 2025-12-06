<html><head></head><body><h1>WebSocket API</h1>
<p>Real-time updates and notifications via WebSocket.</p>
<hr>
<h2>Overview</h2>
<p>WebSocket provides real-time communication for:</p>
<ul>
<li>Job progress updates</li>
<li>Processing status changes</li>
<li>Queue notifications</li>
<li>Live previews</li>
</ul>
<hr>
<h2>Connection</h2>
<h3>Endpoint</h3>
<pre><code>ws://localhost:8000/ws/{client_id}
</code></pre>
<p>Production:</p>
<pre><code>wss://yourdomain.com/ws/{client_id}
</code></pre>
<h3>Client ID</h3>
<p>Generate unique client ID per session:</p>
<pre><code class="language-javascript">const clientId = crypto.randomUUID();
const ws = new WebSocket(`ws://localhost:8000/ws/${clientId}`);
</code></pre>
<hr>
<h2>Authentication</h2>
<p>Include JWT token in connection:</p>
<pre><code class="language-javascript">const token = localStorage.getItem('token');
const ws = new WebSocket(`ws://localhost:8000/ws/${clientId}?token=${token}`);
</code></pre>
<p>Or send after connection:</p>
<pre><code class="language-javascript">ws.onopen = () =&gt; {
  ws.send(JSON.stringify({
    type: 'auth',
    token: 'your-jwt-token'
  }));
};
</code></pre>
<hr>
<h2>Message Format</h2>
<h3>Incoming Messages (Server → Client)</h3>
<p>All messages are JSON:</p>
<pre><code class="language-json">{
  "type": "message_type",
  "data": { ... },
  "timestamp": "2024-12-06T12:00:00Z"
}
</code></pre>
<h3>Message Types</h3>

Type | Description
-- | --
connected | Connection established
job_started | Processing job started
job_progress | Progress update
job_completed | Job finished successfully
job_failed | Job failed with error
queue_update | Queue status changed


<hr>
<h2>Best Practices</h2>
<ol>
<li><strong>Reconnection</strong> - Auto-reconnect on disconnect</li>
<li><strong>Heartbeat</strong> - Send ping every 30 seconds</li>
<li><strong>Exponential backoff</strong> - Increase delay between reconnects</li>
<li><strong>Message queuing</strong> - Queue messages when disconnected</li>
<li><strong>Error handling</strong> - Handle all error cases gracefully</li>
</ol>
<hr>
<h2>Limitations</h2>
<ul>
<li>Max connections per user: 5</li>
<li>Message size limit: 64KB</li>
<li>Idle timeout: 5 minutes (send pings)</li>
<li>No binary messages (JSON only)</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>[[REST API]] - HTTP endpoints</li>
<li>[[Authentication]] - Auth system</li>
<li>[[Architecture]] - System design</li>
</ul></body></html>