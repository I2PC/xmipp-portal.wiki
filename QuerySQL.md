
<pre>
SELECT * 
FROM (experiment NATURAL INNER JOIN experiment_xmipp_user ) AS temp
         NATURAL INNER JOIN xmipp_user 
WHERE xmipp_user.user_name = 'fooo_user' AND xmipp_user.password = 'foo_pass'
</pre>

-- [[Main.JoseRomanBilbaoCastro]] - 22 Apr 2009
