<html>
<body>

<p>
<p>In a nutshell, there is an undocumented <strong>assumption baked into SharePoint Search that the Default Public URL of a Web Application will be crawled</strong>. If you want everything to work auto-magically, crawl the Web Application's Public URL for the Default zone (*Note: the crawler requires Windows Authentication [NTLM or Kerberos] in whatever zone your crawl …meaning your Default zone should include Windows Authentication). <strong>Otherwise, when crawling a non-Default zone, expect things to break</strong> such as contextual queries like "this site" and "this list" as well as inconsistent URLs returned in query results as demonstrated in my first "<a href="https://web.archive.org/web/20190215174015/https://blogs.msdn.microsoft.com/sharepoint_strategery/2013/02/20/beware-crawling-the-non-default-zone-for-a-sharepoint-2013-web-application/">Beware crawling the non-Default zone…</a>" post.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Explaining the Assumption of the Default zone</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If configured correctly (e.g. crawling the Default zone), we would expect all search results from the same Web Application to be relative to URL from which they were queried. For example, assume the following Web Application and Alternate Access Mappings (AAMs):</p>
<!-- /wp:paragraph -->

  > <img width="400" height="130" alt="image" src="https://github.com/user-attachments/assets/96c5cba1-2796-497c-b6e0-67274de2674d" />

<!-- wp:paragraph -->
<p>In this case, a query from the Default zone would render results relative to the Public URL of this zone&nbsp;<a href="http://usersurl/">http://usersUrl</a>, such as:</p>
<!-- /wp:paragraph -->

>  <img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/69639c73-795d-4d3f-bb11-c53938d41c43" />

<!-- wp:paragraph -->
<p>Or, if making the same query from the Extranet zone, the same results would now be relative to&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/">http://externalUsers</a>&nbsp;such as:</p>
<!-- /wp:paragraph -->

>  <img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/b8e42a25-6c1a-47f1-9ee2-a7eaf432b68f" />

<!-- wp:paragraph -->
<p>…and so on for any of the five zones for this Web Application.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This behavior above occurs because the Query Processing component uses the Alternate Access Mappings to map the URLs in Search results to match the zone from which the query is made.&nbsp;<strong>For this behavior to work, it predicates that the QPC assume URL-based properties in the Search Index correspond with the Default Public URLs</strong>&nbsp;from each Web Application.</p>
<!-- /wp:paragraph -->

>  <img width="500" height="220" alt="image" src="https://github.com/user-attachments/assets/fdaa819b-1e6e-41c9-b29e-b3e499a628db" />

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>If the URLs in the Search Index match the Default Public URL for a Web Application, the URLs in results can be properly re-mapped to the current zone as above</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>However, if the URLs in the Search Index DO NOT match the Default Public URL for any Web Application in the AAMs, then no re-mapping occurs (<strong>spoiler alert:</strong> this explains the behavior in my "<a href="https://web.archive.org/web/20190208065137/http:/blogs.msdn.com/b/sharepoint_strategery/archive/2013/02/20/beware-crawling-the-non-default-zone-for-a-sharepoint-2013-web-application.aspx">Beware crawling the non-Default zone…</a>" post, which I'll explain further below)</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>Crawl the Public URL of the Default Zone</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>There is an oft referenced TechNet for "<a href="https://web.archive.org/web/20190208065137/http:/technet.microsoft.com/en-us/library/cc262350(v=office.15).aspx">Plan for user authentication…</a>", which notes "<em>If NTLM authentication is not configured on the default zone, the crawl component can use a different zone that is configured to use NTLM authentication</em>".&nbsp;<strong>Although</strong>&nbsp;<strong>it isn't technically&nbsp;</strong><strong><em>unsupported</em></strong><strong>&nbsp;to crawl a non-Default zone, it might as well should be</strong>&nbsp;– when doing so, Search won't behave as expected as noted above and further explained below. Being said, in my opinion, this statement from the&nbsp;<em>Plan for user authentication</em>&nbsp;article is misguided at best and will only lead you to frustration.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In its place, we helped get this written (by the Search folks rather than the Authentication folks), so I would defer to this guidance instead:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><a href="https://web.archive.org/web/20190208065137/http:/technet.microsoft.com/en-us/library/dn535606(v=office.15).aspx"><strong>Best practices for crawling in SharePoint Server 2013</strong></a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Particularly, the section:&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/technet.microsoft.com/en-us/library/dn535606(v=office.15).aspx">Crawl the default zone of SharePoint web applications</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The most common reasoning I hear for crawling the non-Default zone typically (and reasonably) stems from a business need to use a custom claims provider (e.g. SAML/ADFS) as the Authentication method used in the Default zone, but also needing to make Windows Authentication available in another zone to facilitate the SharePoint Search crawl component.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If you are unable to configure in a way where the Default zone uses Windows Authentication and the extended zone uses your custom claims provider, then the only viable option entails:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Configure BOTH a custom claims provider and Windows Authentication</strong> (e.g. NTLM) in the Default zone of the Web Application</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>And implement a custom login</strong> form such as <a href="https://web.archive.org/web/20190208065137/http:/blogs.msdn.com/b/russmax/archive/2014/10/31/bypassing-multiple-authentication-providers-in-sharepoint-2013.aspx">the one by Russ Maxwell here</a> (SP2013) or <a href="https://web.archive.org/web/20190208065137/http:/blogs.technet.com/b/speschka/archive/2011/04/30/bypassing-the-multi-authentication-provider-selection-page-in-sharepoint-2010.aspx">the one by Steve Peschka here</a> (SP2010)<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>Without the custom login form, the crawler won't know how to pick which authentication method to use and crawls will fail</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Depending on your implementation, you may also need to change to a "<em>Custom Sign In Page</em>" for the Web Application</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list --></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:table {"hasFixedLayout":false} -->
<figure class="wp-block-table">
Updated (July 2016) Avoid Heads up when using "/_trust/default.aspx?trust=name-of-your-trusted-identity-provider" as the Custom Sign in Page as this will break Office integration and users will not be redirected properly for authentication when opening client application. *I originally said "Avoid using..." and updated this to "heads up when using..." because it will break the Office integration. However, there is a VERY easy workaround of simply logging in with the browser before attempting to open files with the Office clients. Alternatively, in the comments, someone else noted the use of a registry key setting (e.g. "RefreshFormBasedAuthCookie") as another potential workaround (but that one is outside of my wheelhouse, so I'll defer to the KB for any further details).
--


</figure>
<!-- /wp:table -->

<!-- wp:paragraph -->
<p>Impacts of crawling the non-Default zone</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For example, assume the same Web Application and AAMs as above. If the SharePoint Search Content Source has&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/non-default-url/">http://non-default-url</a>&nbsp;as the start address (<strong>which is not advised</strong>, but assumed for this example to prove a point), then URL-based Managed Properties (MPs) in the index will now all [incorrectly] be relative to this&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/non-default-url/">http://non-default-url</a>&nbsp;as illustrated below (<strong>spoiler alert:</strong>&nbsp;this is why contextual scope queries break… but I'll illustrate that further down)</p>
<!-- /wp:paragraph -->

>   <img width="550" height="225" alt="image" src="https://github.com/user-attachments/assets/db31d280-0563-4e1d-bdfd-2b42b65153d6" />


<!-- wp:paragraph -->
<p>As noted above, the QPC assumes URLs correlate with the Default Public URLs - if the URL-based MPs in the Search Index DO NOT match the Default Public URL for any Web Application in the AAMs, then no re-mapping can occur. In this new scenario (*assuming a full crawl occurred since changing the Content Source with this new start address), we can demonstrate this behavior when the user now browses&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/">http://externalUsers</a>&nbsp;and issues the same query as before.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For this, the URL-based MPs in the Search Index all contain values relative to&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/non-default-url/">http://non-default-url</a>, which does not match the Default Public URL. Therefore, the QPC cannot correctly re-mapped search results with the URL of the current zone (e.g.&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/">http://externalUsers</a>). Instead, the results will all remain relative to the URL that was crawled (which is the value in the Index) as below:</p>
<!-- /wp:paragraph -->

>  <img width="540" height="205" alt="image" src="https://github.com/user-attachments/assets/7947d120-9df2-45c4-b2db-73d257fc869c" />

<!-- wp:paragraph -->
<p>In my "<a href="https://web.archive.org/web/20190208065137/http:/blogs.msdn.com/b/sharepoint_strategery/archive/2013/02/20/beware-crawling-the-non-default-zone-for-a-sharepoint-2013-web-application.aspx">Beware crawling the non-Default zone…</a>" post, I provide these scenarios in further detail. The takeaway should simply be that the results show the incorrect URL root because that is the URL that is in the Search Index when crawling a non-Default zone.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This goes back to the undocumented assumption baked into SharePoint Search that the Default Public URL of a Web Application will be crawled. Because, in this example scenario, the non-Default URL was crawled, this built-in assumption is not valid and thus the results cannot be mapped back to the appropriate zone when rendering of query results occurs.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For similar reasons, this also begins to explain why&nbsp;<strong>contextually scoped queries such as "this site" or "this list" return no results if crawling the non-Default zone</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Avoid Server Name Mappings</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Another misconception I hear is to simply use Server Name Mappings to overcome the problems that manifest by crawling a non-Default zone. However,&nbsp;<strong>Server Name Mappings are not intended for SharePoint content</strong>&nbsp;and using them will cause you more grief (e.g. not all Managed Properties adhere to this mapping, so you'll end up with inconsistencies in URL-based MPs, which also breaks OWA), especially in SP2013 …<strong>it isn't technically&nbsp;</strong><strong><em>unsupported</em></strong><strong>&nbsp;to use them, but it too might as well be&nbsp;</strong>(e.g. it's going to break things in an expected manner and you'll likely never get a fix for any of these because Server Name Mappings are not intended for this purpose).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>However, when Server Name Mappings get introduced, the problem only gets worse (particularly for SP2013). Because not all Managed Properties *adhere to this mapping, you will end up with inconsistencies in URL-based MPs such as below (*Server Name Mappings aren't intended for SharePoint content, so these MPs do not adhere to the mappings effectively by design)</p>
<!-- /wp:paragraph -->

>  <img width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/cd26ade6-1ce7-44e4-8ad9-3dccfc5a8f91" />

<!-- wp:paragraph -->
<p>It's worth pointing out that the&nbsp;<strong>ServerRedirectedUrl</strong>&nbsp;Managed Property is one of these MPs that do not get re-mapped. With both&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/msdn.microsoft.com/en-us/library/office/ff407618(v=office.14).aspx">FAST Search for SP2010</a>&nbsp;and SharePoint 2013, this MP holds the "<em>URL used in association with [Office Web Apps (OWA)]. This enables you to provide thumbnail previews in the result.</em>" By impacting this MP, expect the document previews in the search results to break.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Similarly, the&nbsp;<strong>SPSiteURL</strong>, which holds the URL of the SharePoint site where the matching item is located – and commonly used for refinement, does not get re-mapped. For example, assume the user browses to Default zone and attempts to refine by the Site Collection. In this case, there will be no matches because&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/usersurl/">http://usersUrl</a>&nbsp;(the Default Public URL) does not match&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/nondefaulturl/">http://nonDefaultUrl</a>&nbsp;(the value in the SPSiteURL MP in the Search Index).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>As a side note:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/sp2013searchtool.codeplex.com/">SharePoint 2013 Search Query Tool on CodePlex</a>&nbsp;is a great way to see the inconsistency of URL-based properties when Server Name Mappings have been configured. To knowledge, this impacts at least the following managed properties such as OriginalPath, Path, SitePath, ParentLink, ServerRedirectedUrl, and SPSiteUrl...</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Why this Breaks Contextual Queries</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Let's continue to assume the earlier [ill-advised] configuration with&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/non-default-url/">http://non-default-url</a>&nbsp;as the start address in the SharePoint Search Content Source (and, for simplicity, assume no Server Name Mappings are configured – although it would not make much difference for the examples below). Now, the user navigates to&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/">http://externalUsers</a>&nbsp;and issues a query using "This Site" (which is the default Result Source for a SharePoint Team Site search box).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In this case, the request is submitted to&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/_layouts/15/osssearchresults.aspx?u=http%3A%2F%2Fexternalusers&amp;k=bowling%20pins">http://externalUsers/_layouts/15/osssearchresults.aspx?<strong>u=</strong>http%3A%2F%2Fexternalusers&amp;<strong>k=</strong>bowling%20pins</a>, which fires the query. In this URL, we see two noteworthy parameters (which I've URL decoded for an easier read):</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>u</strong>=http://externalusers (which provides a <strong>U</strong>rl context for the "This Site" part of the query)</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>k</strong>=bowling pins (which defines the <strong>K</strong>eyword being queried)</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>With contextually scoped queries (e.g. "this site" or "this list"), the Query Processing component uses the AAMs to re-map the URL in the&nbsp;<strong>u</strong>&nbsp;parameter&nbsp;<em>BEFORE</em>&nbsp;submitting the query to the Index.&nbsp;<strong>Here again, we have evidence of the baked in assumption that the Default URL is expected in the Search Index</strong>&nbsp;because the QPC specifically maps this&nbsp;<strong>u</strong>&nbsp;parameter value&nbsp;<em>…wait for it…</em>&nbsp;to the Default Public URL.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>To continue this example,<strong>&nbsp;the&nbsp;</strong><strong>u</strong><strong>&nbsp;parameter value gets remapped&nbsp;</strong>from&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/externalusers/">http://externalusers</a>&nbsp;to&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/usersurl/">http://usersurl</a>&nbsp;(e.g. the Default zone)&nbsp;<em>BEFORE</em>&nbsp;submitting the query to the Search Index as below:</p>
<!-- /wp:paragraph -->

>  <img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/dbc2b3e0-fe13-4c34-8fb7-271cb37c959d" />

<!-- wp:paragraph -->
<p>However, because the Search&nbsp;Index&nbsp;only has MPs with&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/non-default-url/">http://non-default-url</a>,&nbsp;<strong>this contextually scoped query will find zero results</strong>&nbsp;because nothing matches&nbsp;<a href="https://web.archive.org/web/20190208065137/http:/usersurl/">http://usersurl</a>&nbsp;(which is the result of the QPC converting the&nbsp;URL passed in&nbsp;with the&nbsp;<strong>u</strong>&nbsp;parameter at query time into the Default Public URL). Whereas, by&nbsp;simply crawling the Default Public URL, the underlying assumption (e.g. that the Default zone got crawled) remains valid and allows for the contextual query to properly limit results by the appropriate site URL regardless of the originating zone from which the query is performed.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Avoid Manually Modifying Public URLs in AAMs</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Another pitfall I see is direct modification of the Public URLs in the Alternate Access Mappings (*Note: You can pretty much add or remove Internal URLs all day long – the potential trouble occurs when modifying the Public URLs for a Web Application).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>When extending a web application, two things occur:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li>The new AAM for this new zone is created</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>…and, more importantly, a corresponding IIS Site is created for this new zone</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>However,&nbsp;<strong>when just creating the AAM by only using the "Mange AAMs" page in Central Admin, the corresponding IIS Site doesn't get created</strong>. Keep in mind that the web.config and site bindings live in the IIS site, so it's actually creating an ambiguous scenario for SharePoint and more typically, for any customizations [that won't be properly] registered with the existing web.config. This is why SharePoint reports a warning message in ULS if you create the new zone by simply modifying Public URLs rather than extending the Web Application.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Being said,<strong>&nbsp;you technically&nbsp;</strong><strong><em>CAN</em></strong><strong>&nbsp;create a new zone by modifying the AAMs from Central Admin, but I advise against it</strong>&nbsp;in almost all cases (personally, I wish a giant warning could be added to the "Edit Public URLs" page from Central Admin if not removed outright). If you do change Public URLs directly, just make sure you handle all the other manual pieces (e.g. web.config and IIS bindings) and account for this when enabling the Web Application service on another server in the Farm.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Summary</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I probably sound like a broken record at this point, but I have to reiterate this again. There is an undocumented&nbsp;<strong>assumption baked into SharePoint Search that the Default Public URL of a Web Application will be crawled</strong>. By not crawling the Default URL, you will see the unexpected behaviors described below:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>Contextual scopes (like "this site" and "this list") will break and not return any results</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Cross-Web App queries will not map to the correct zone (this is what's being described in the post below stating "<em>when I visit the search center from intranet zone, the items returned in search result page have URL for intranet zone corresponding to their specific web application also</em>"), and I have described this same behavior <a href="https://web.archive.org/web/20190208065137/https:/channel9.msdn.com/Events/SharePoint-Conference/2014/SPC375">here</a> [SPC] and <a href="https://web.archive.org/web/20190208065137/http:/blogs.msdn.com/b/sharepoint_strategery/archive/2013/02/20/beware-crawling-the-non-default-zone-for-a-sharepoint-2013-web-application.aspx">here</a> [blog].</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Similarly, if you use Server Name Mappings with SharePoint content (particularly in SharePoint 2013), the results will be further impacted in a negative way:</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Server Name Mappings were not intended/designed for SharePoint content</strong>, so they are not expected to work</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Server Name Mappings do not re-map all URL based Managed Properties in the Search Index </strong>(see the first bullet point ...again, not intended for this), so using Server Name Mappings will actually result in an inconsistency in your Search Index</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Office Web Apps will break because<strong> the ServerRedirectedUrl MP does not get re-mapped</strong>, so the iFrame used to render the OWA part will actually reference the URL root that was crawled rather than the default URL</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>I hope this helps</p>
<!-- /wp:paragraph --><!--EndFragment-->
