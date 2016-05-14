Directory structure
===================

This page documents the Zulip directory structure and how to decide where to put a file.

Scripts
-------

<table>
<colgroup>
<col width="20%" />
<col width="80%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>scripts/</code></td>
<td align="left">Scripts that production deployments might run manually (e.g. <code>restart-server</code>)</td>
</tr>
<tr class="even">
<td align="left"><code>scripts/lib/</code></td>
<td align="left">Scripts that are needed on production deployments but humans should never run</td>
</tr>
<tr class="odd">
<td align="left"><code>scripts/setup/</code></td>
<td align="left">Tools that production deployments will only run once, during installation</td>
</tr>
<tr class="even">
<td align="left"><code>tools/</code></td>
<td align="left">Development tools</td>
</tr>
</tbody>
</table>

Bots
----

<table>
<colgroup>
<col width="26%" />
<col width="73%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>api/integrations</code></td>
<td align="left">Bots distributed as part of the Zulip API bundle.</td>
</tr>
<tr class="even">
<td align="left"><code>bots/</code></td>
<td align="left">Previously Zulip internal bots. These usually need a bit of work.</td>
</tr>
</tbody>
</table>

Management commands
-------------------

<table>
<colgroup>
<col width="22%" />
<col width="77%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>zerver/management/commands/</code></td>
<td align="left">Management commands one might run at a production deployment site (e.g. scripts to change a value or deactivate a user properly)</td>
</tr>
</tbody>
</table>

Views
-----

<table>
<colgroup>
<col width="44%" />
<col width="56%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>zerver/tornadoviews.py</code></td>
<td align="left">Tornado views</td>
</tr>
<tr class="even">
<td align="left"><code>zerver/views/webhooks.py</code></td>
<td align="left">Webhook views</td>
</tr>
<tr class="odd">
<td align="left"><code>zerver/views/messages.py</code></td>
<td align="left">message-related views</td>
</tr>
<tr class="even">
<td align="left"><code>zerver/views/__init__.py</code></td>
<td align="left">other Django views</td>
</tr>
</tbody>
</table>

Jinja2 Compatibility Files
--------------------------

<table>
<colgroup>
<col width="35%" />
<col width="64%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>zproject/jinja2/__init__.py</code></td>
<td align="left">Jinja2 environment</td>
</tr>
<tr class="even">
<td align="left"><code>zproject/jinja2/backends.py</code></td>
<td align="left">Jinja2 backend</td>
</tr>
<tr class="odd">
<td align="left"><code>zproject/jinja2/compressors.py</code></td>
<td align="left">Jinja2 compatible functions of Django-Pipeline</td>
</tr>
</tbody>
</table>

Static assets
-------------

<table>
<colgroup>
<col width="12%" />
<col width="87%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>assets/</code></td>
<td align="left">For assets not to be served to the web (e.g. the system to generate our favicons)</td>
</tr>
<tr class="even">
<td align="left"><code>static/</code></td>
<td align="left">For things we do want to both serve to the web and distribute to production deployments (e.g. the webpages)</td>
</tr>
</tbody>
</table>

Puppet
------

<table>
<colgroup>
<col width="20%" />
<col width="79%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>puppet/zulip</code></td>
<td align="left">For configuration for production deployments</td>
</tr>
</tbody>
</table>

Templates
---------

<table>
<colgroup>
<col width="32%" />
<col width="67%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>templates/zerver</code></td>
<td align="left">For Jinja2 templates for the backend (for zerver app)</td>
</tr>
<tr class="even">
<td align="left"><code>static/templates</code></td>
<td align="left">Handlebars templates for the frontend</td>
</tr>
</tbody>
</table>

Tests
-----

<table>
<colgroup>
<col width="36%" />
<col width="50%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>zerver/tests/</code></td>
<td align="left"><blockquote>
<p>Backend tests</p>
</blockquote></td>
</tr>
<tr class="even">
<td align="left"><code>frontend_tests/node</code></td>
<td align="left"><blockquote>
<p>Node Frontend unit tests</p>
</blockquote></td>
</tr>
<tr class="odd">
<td align="left"><code>frontend_tests/tests</code></td>
<td align="left"><blockquote>
<p>Casper frontend tests</p>
</blockquote></td>
</tr>
</tbody>
</table>

Documentation
-------------

<table>
<colgroup>
<col width="19%" />
<col width="66%" />
</colgroup>
<tbody>
<tr class="odd">
<td align="left"><code>docs/</code></td>
<td align="left">Source for this documentation</td>
</tr>
</tbody>
</table>

You can consult the repository's .gitattributes file to see exactly which components are excluded from production releases (release tarballs are generated using tools/build-release-tarball).