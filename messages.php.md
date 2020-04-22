`messages.phpmessages.php`

## 


### Package
\zorg
### DEPRECATED
<p>require_once dirname(<strong>FILE</strong>) .'/includes/main.inc.php';</p>
<p>//echo head(27);
$smarty-&gt;assign('tplroot', array('page_title' =&gt; 'IMAP Messages'));
$smarty-&gt;display('file:layout/head.tpl');
if($_SESSION['user_id']) {
if($_SESSION['user_id']) {</p>
<p>$imap = new imap($user-&gt;mail_username, $user-&gt;mail_userpw);
if(count($_POST['check']) &gt; 0 &amp;&amp; $_POST['del']) {
foreach($_POST['check'] as $to_del) {
imap_delete($imap-&gt;conn, $to_del);<br />
}<br />
imap_expunge($imap-&gt;conn);
//header(&quot;Location: messages.php?&quot;.session_name().&quot;=&quot;.session_id()); // rem by db
}
if(!$_GET['do']) {
echo imapStatic::getOverview($imap);
} else
if($_GET['do'] == &quot;view&quot; &amp;&amp; $_GET['uid']) {
echo imapStatic::getMail($_GET['uid'],$imap);
} else
if($_GET['do'] == &quot;new&quot;) {
echo imapStatic::newMail($_GET['toid']);
} else
if($_GET['do'] == &quot;reply&quot; &amp;&amp; $_GET['message_id'] &gt; 0) {
echo imapStatic::replyMail($imap, $_GET['message_id']);
} else
if($_GET['do'] == &quot;send&quot;) {
imap::sendMail(
$_POST['mailto'],
$_POST['subject'],
$_POST['message'],
&quot;From: &quot;.$user-&gt;username.&quot; <a href="mailto:&quot;.$user-&gt;username.&quot;@zorg.ch">".$user-&gt;username."@zorg.ch</a>\n&quot;
);
echo &quot;<b>Nachricht gesendet!</b><br />&quot;;
echo imapStatic::getOverview($imap);
//echo imapStatic::newMail($imap, $_GET['message_id']);
} else
if($_GET['do'] == &quot;delete&quot; &amp;&amp; $_GET['message_id'] &gt; 0) {
imap_delete ($imap-&gt;conn, $_GET['message_id']);
imap_expunge($imap-&gt;conn);
echo &quot;<b>Nachricht gel?scht!</b><br />&quot;;
echo imapStatic::getOverview($imap);
}</p>
<p>$imap-&gt;close();
}
}
//echo foot(1);
$smarty-&gt;display('file:layout/footer.tpl');</p>







