<h1>Team generator</h1>
<p>This REST API splits a list of players into two teams using different
algorithms. Written as a Python REST API on Flask.</p>

<p>Player skill is modelled with <a href="https://openskill.me">OpenSkill</a>
(PlackettLuce). Each player carries <code>mu</code> and <code>sigma</code>
(both are returned so the caller can persist them), but teams are balanced and
ranked by the OpenSkill <em>ordinal</em> — a conservative single-number
estimate, <code>mu - 3*sigma</code> — which is what we surface instead of raw
<code>mu</code>.</p>

<p>To use the app you need to start a Docker container.</p>
<pre>docker run -d -p 5000:5000 ghcr.io/milan-koudelka/teamgenerator</pre>
<p>Tags: <code>latest</code> (newest <code>master</code>) and the full commit
SHA of every build, for pinning a version. The old
<code>docker.io/koudisek/teamgenerator</code> image is no longer updated.</p>

<h2>REST API</h2>
Send a request with the list of players and get back the two teams as JSON.

<h3>Skill model &amp; defaults</h3>
<p><code>mu</code> and <code>sigma</code> (uncertainty) are optional. Any player
without them gets the OpenSkill defaults — this is what all players have at the
start, and what every newly registered player gets:</p>
<ul>
<li><code>mu</code> = <strong>25.0</strong></li>
<li><code>sigma</code> = <strong>8.3333</strong> (25 / 3)</li>
<li>ordinal at default = <strong>0.0</strong> (25 − 3 × 8.3333)</li>
</ul>
<p>Since everyone starts identical, teams are balanced until real match
results start moving individual ratings.</p>

<h3>Balancing females</h3>
<p>Set <code>"balance_females": true</code> at the top level of the request to
keep the number of females equal in both teams. It works with every endpoint
and is <strong>disabled by default</strong>. With an odd number of females one
team has exactly one more. When the number of players is odd too, that is
always the larger team, so the smaller team never has more females; with a
single female she then lands in the larger team. With zero females the flag
changes nothing.</p>

<h3>Order of the players</h3>
<p>In every response each team lists its players <strong>strongest first</strong>
(by OpenSkill ordinal, equal ones by id), and the JSON keeps that order.</p>

<h3>Which team is A, and splits already played</h3>
<p>The service keeps no state, so the caller sends what it knows. All of these
fields are optional and work with every endpoint (<code>/rand</code>,
<code>/topdown</code>, <code>/avg</code> and <code>/avg-all</code>):</p>
<ul>
<li><code>"facilitator": "id"</code> &mdash; the person running the draw. If they
are playing they are in <code>team_a</code>, so they always know which side is
theirs. Without it (or if they are not playing) the team holding the
strongest player is A (equally strong players are told apart by id), so the
labels never depend on the order the players were sent in.</li>
<li><code>"played": [{"team_a": [ids], "team_b": [ids]}, ...]</code> &mdash; splits
already played, <strong>oldest first</strong>. <code>/avg</code>,
<code>/topdown</code> and <code>/rand</code> avoid them while any other split
exists (see below) and <code>/avg-all</code> flags them. Which side is
called A does not matter for that. It matters for the <em>last</em> entry, the
split played last: if a result is that same split it keeps those sides,
whatever <code>facilitator</code> says, so a continued match never swaps
teams.</li>
</ul>
<p>Draw responses (<code>/rand</code>, <code>/topdown</code>, <code>/avg</code>)
also carry <code>method</code> (what actually produced the teams),
<code>already_played</code> and <code>repeat_avoided</code>. With a
<code>played</code> list a draw behaves like this:</p>
<ul>
<li>The split is not played yet: returned as usual.</li>
<li><code>/rand</code> lands on a played split: it draws again (up to 30 times).</li>
<li>Otherwise the most balanced unplayed split is returned, with
<code>"method": "avg"</code> and <code>"repeat_avoided": true</code> (for
<code>/avg</code> the method stays <code>avg</code>).</li>
<li>Every split has been played (easy with few players): a random one is
returned, but not the last entry of <code>played</code> unless it is the only one, with
<code>"method": "rand"</code> and <code>"already_played": true</code>.</li>
<li>More than 24 players cannot be enumerated: a played <code>/topdown</code> or
<code>/rand</code> result is returned as it is, with
<code>"already_played": true</code>.</li>
</ul>

<h3>Validation &amp; limits</h3>
<ul>
<li>At least 2 players are required; any malformed input (missing
<code>players</code>, non-numeric <code>mu</code>/<code>sigma</code>,
<code>male</code> outside 0/1, non-boolean <code>balance_females</code>)
is answered with <strong>HTTP 400</strong> and a JSON
<code>{"error": "..."}</code> body.</li>
<li><code>avg</code> and <code>combinations</code> try every combination, so
they accept at most <strong>24 players</strong> (400 above that);
rand/topdown have no cap.</li>
<li><code>facilitator</code>, <code>played</code> and
<code>limit</code> are validated too (400 if malformed).</li>
<li>Request bodies over 1&nbsp;MB are rejected with 413.</li>
<li>Successful responses are <code>application/json</code>, HTTP 200.</li>
</ul>

<h3>Create a JSON file</h3>
<pre>
{
  "balance_females": false,
  "players":
     {
       "1": { "mu": 25, "sigma": 8.333, "male": 0 },
       "2": { "mu": 20, "sigma": 8.333, "male": 0 },
       "3": { "male": 0 }
     }
}
</pre>

<h3>Endpoints</h3>
<ul>
<li>rand - split players into teams randomly</li>
<li>topdown - snake draft by OpenSkill ordinal</li>
<li>avg - balance the two teams by average OpenSkill ordinal</li>
<li>avg-all - like avg, but lists every way to split the players, most balanced first (<code>avg</code> is its first entry)</li>
</ul>

<h4>/avg-all</h4>
<p>The same ranking <code>/avg</code> uses, but instead of the single best split
it returns the list. With <code>limit</code> 1 and no <code>played</code> it is
the split <code>/avg</code> returns. Unlike <code>/avg</code> it never skips
played splits, it only flags them. Returns
<code>{"total": N, "combinations": [...]}</code>: the <code>limit</code> most
balanced splits (default 20, 1 to 200; <code>total</code> is how many
there are in all, for 12 players 462). Each item has <code>team_a</code> and
<code>team_b</code> like the other endpoints, the same figures <code>/avg</code>
reports (<code>avg_player_ordinal_difference</code>, females and so on) and
<code>already_played</code>. Every split is listed once, with
<code>balance_females</code> honoured as in <code>/avg</code>.</p>

<h4>Example requests</h4>
<pre>
curl --json "$(cat data3.json)" http://127.0.0.1:5000/rand | jq
curl --json "$(cat data12.json)" http://127.0.0.1:5000/topdown | jq
curl --json "$(cat data12.json)" http://127.0.0.1:5000/avg | jq
curl --json "$(cat data12.json)" http://127.0.0.1:5000/avg-all | jq
</pre>

<h2>Development</h2>
<pre>
python3 -m venv venv && venv/bin/pip install -r requirements-dev.txt
venv/bin/ruff check . && venv/bin/ruff format --check .   # linter
venv/bin/pytest                                           # unit + integration tests
</pre>
<p>CI (GitHub Actions, <code>.github/workflows/ci.yml</code>) runs ruff and
pytest on every push and pull request; a push to <code>master</code>
additionally builds and publishes the multi-arch (amd64+arm64) image to the
GitHub Container Registry as <code>ghcr.io/milan-koudelka/teamgenerator</code>
(<code>latest</code> and the commit SHA). Publishing uses the workflow's
<code>GITHUB_TOKEN</code>, no secrets are needed. The image is never built or
pushed by hand. The package is public like this repository; if GitHub created
it as private, change it under Package settings, Change visibility. The
container runs gunicorn as an unprivileged user.</p>
