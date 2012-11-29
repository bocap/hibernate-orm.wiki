The name here comes from the name often used on the database side.  It represents a connection/transaction; a session with the user.  The proposal here is to simplify Hibernate's Connection and transaction management.  The high-level view would be a class named JdbcSession that aggregates the notion of LogicalConnection with *some* representation of transaction.

More to come...

<a href="https://github.com/hibernate/hibernate-orm/wiki/Proposal---JdbcSession#disqus_thread" data-disqus-identifier="{{ page.url }}"></a>
<div id="disqus_thread"></div>
<script type="text/javascript">
/* * * CONFIGURATION VARIABLES: EDIT BEFORE PASTING INTO YOUR WEBPAGE * * */
var disqus_shortname = 'hibernate-orm';
var disqus_identifier = 'https://github.com/hibernate/hibernate-orm/wiki/Proposal---JdbcSession';
var disqus_url = 'https://github.com/hibernate/hibernate-orm/wiki/Proposal---JdbcSession';

/* * * DON'T EDIT BELOW THIS LINE * * */
(function() {
var dsq = document.createElement('script'); dsq.type = 'text/javascript'; dsq.async = true;
dsq.src = 'http://' + disqus_shortname + '.disqus.com/embed.js';
(document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(dsq);
})();
</script>
<noscript>Please enable JavaScript to view the <a href="http://disqus.com/?ref_noscript">comments powered by Disqus.</a></noscript>
<a href="http://disqus.com" class="dsq-brlink">blog comments powered by <span class="logo-disqus">Disqus</span></a>



<script type="text/javascript">
		/* * * CONFIGURATION VARIABLES: EDIT BEFORE PASTING INTO YOUR WEBPAGE * * */
var disqus_shortname = 'hibernate-orm';
var disqus_identifier = 'https://github.com/hibernate/hibernate-orm/wiki/Proposal---JdbcSession';
var disqus_url = 'https://github.com/hibernate/hibernate-orm/wiki/Proposal---JdbcSession';

		/* * * DON'T EDIT BELOW THIS LINE * * */
		(function () {
			var s = document.createElement('script'); s.async = true;
			s.type = 'text/javascript';
			s.src = 'http://' + disqus_shortname + '.disqus.com/count.js';
			(document.getElementsByTagName('HEAD')[0] || document.getElementsByTagName('BODY')[0]).appendChild(s);
		}());
	</script>