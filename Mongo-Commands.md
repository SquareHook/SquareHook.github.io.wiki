## Mongo Dump to a specific directory
mongodump --host mongodb.example.net --port 27017 --username application -- password appPass --db production --out C:/mongodumps/exampledir

## Mongo Restore from a specific directory
mongorestore [path to directory]

<div class="section" id="restore-backups-to-non-local-mongod-instances">
<h4>Restore Backups to Non-Local <tt class="docutils literal"><span class="pre">mongod</span></tt> Instances<a class="headerlink" href="#restore-backups-to-non-local-mongod-instances" title="Permalink to this headline">¶</a></h4>
<p>By default, <a class="reference internal" href="../../reference/program/mongorestore/#bin.mongorestore" title="mongorestore"><tt class="xref mongodb mongodb-program docutils literal"><span class="pre">mongorestore</span></tt></a> connects to a MongoDB instance
running on the localhost interface (e.g. <tt class="docutils literal"><span class="pre">127.0.0.1</span></tt>) and on the
default port (<tt class="docutils literal"><span class="pre">27017</span></tt>). If you want to restore to a different host or
port, use the <em class="xref std std-option">--host</em> and <em class="xref std std-option">--port</em> options.</p>
<p>Consider the following example:</p>
<div class="highlight-sh"><div class="highlight"><pre><span></span>mongorestore --host mongodb1.example.net --port <span class="m">3017</span> --username user --password pass /opt/backup/mongodump-2013-10-24
</pre></div>
</div>
<p>As above, you may specify username and password connections if your
<a class="reference internal" href="../../reference/program/mongod/#bin.mongod" title="mongod"><tt class="xref mongodb mongodb-program docutils literal"><span class="pre">mongod</span></tt></a> requires authentication.</p>
</div>