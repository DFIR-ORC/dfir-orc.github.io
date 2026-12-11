.. _upload-ref:

====================
Upload Configuration
====================

DFIR-ORC can send what it collects to a remote destination while it runs.
The upload is configured with the ``upload`` element, in the :doc:`WolfLauncher configuration <wolf_config>` or in a :doc:`local configuration file <orc_local_config>`.
The same element, with the same attributes, is used in both files.

The files sent are:

* the archives of the command sets (each archive is sent as soon as it is complete),
* the files the collection writes about itself: the :doc:`outline <outline>`, the :doc:`outcome <outcome>`, the log file and the console output file, unless their element carries ``upload="no"`` (see :ref:`wolf_config-run-artifacts`).


| <`upload <#upload-element>`_ attributes="..." >
|    <`header <#header-element>`_> *value* </header>
|    <`rest <#rest-element>`_ attributes="..." >
|        <`header <#rest-element>`_> *value* </header>
|        <`response <#rest-element>`_ attributes="..." />
|        <`form <#rest-element>`_ attributes="..." />
|    </rest>
| </upload>
| <`upload <#fallback-list-and-retry>`_ attributes="..." /> *(a fallback for the first one)*
|
| <`uploads <#several-destinations>`_ attributes="...">
|    <`destination <#several-destinations>`_ attributes="...">
|        <upload attributes="..." />
|    </destination>
| </uploads>


Methods
=======

The ``method`` attribute selects how files are sent.

.. csv-table::
    :header: Value, Server, Description
    :align: left
    :widths: auto

    ``filecopy``, ``file://<host>``, "Copy to a Windows share (SMB). The copy is done by DFIR-ORC itself, synchronously."
    ``bits``, ``file://<host>``, "Copy to a Windows share through the Background Intelligent Transfer Service (BITS)."
    ``bits``, ``http://<host>`` or ``https://<host>``, "Upload to an IIS server with the BITS server extension."
    ``rest``, ``http://<host>`` or ``https://<host>``, "Upload to an HTTP(S) endpoint through a list of requests described by ``rest`` elements (added in 10.4.0)."

Method names are case insensitive.


.. _upload-upload-element:

``upload`` Element
==================

*optional=yes, default=no upload*, parent element: ``wolf`` (WolfLauncher configuration) or ``dfir-orc`` (local configuration)

Common Attributes
-----------------

* **method** *(optional=no, default=N/A)*
        ``filecopy``, ``bits`` or ``rest``, see `Methods`_.
* **server** *(optional=no, default=N/A)*
        The server as a URL: ``file://<host>``, ``http://<host>[:<port>]`` or ``https://<host>[:<port>]``. For ``bits`` and ``rest`` over HTTP(S), give the host and the optional port only, without a path. Environment variables are expanded; a variable that is not defined is an error.
* **path** *(optional=yes, default=/ or \\ depending on the method)*
        For a share, the share name and the folder in it (for instance ``\Share\Collect``). For BITS over HTTP(S), the virtual directory. Refused with ``rest``, whose request paths are given by the ``rest`` elements. Environment variables are expanded.
* **uri** *(optional=yes, default=N/A)*
        The whole target in one value: scheme, optional ``user:password@``, host, port and path. It cannot be combined with ``server``, ``path``, ``user`` or ``password``. It is expanded from environment variables, so a credential can be kept out of the configuration file (``uri="%ORC_UPLOAD_URI%"``).
* **job** *(optional=yes, default=none)*
        Name of the upload operation (the BITS job name).
* **user** *(optional=yes, default=none)*
        The account used to sign in to the server. ``user`` and ``password`` are not expanded from environment variables. See :ref:`upload-identity` for what happens without it.
* **password** *(optional=yes, default=none)*
        The password of ``user``.
* **authscheme** *(optional=yes, default=for filecopy and bits Anonymous without ``user`` and ``password`` and Negotiate with them, Anonymous for rest)*
        The authentication scheme. Values: ``Anonymous``, ``Basic``, ``NTLM``, ``Kerberos``, ``Negotiate``, and ``AWSv4`` (``rest`` only). See :ref:`upload-identity`.
* **operation** *(optional=yes, default=copy)*
        ``copy`` or ``move``. With ``move``, the local file is deleted once it is uploaded.
* **mode** *(optional=yes, default=sync)*
        ``sync`` or ``async``. With ``async``, a BITS upload may finish after DFIR-ORC exits. ``filecopy`` ignores this attribute (its copy is always synchronous) and ``rest`` refuses ``async``.
* **include** *(optional=yes, default=none)*
        A comma (or semicolon) separated list of patterns, matching the file name of the files to upload. When missing, all files are uploaded (if not excluded, see below). When specified, only files whose name matches one of the patterns are uploaded.
* **exclude** *(optional=yes, default=none)*
        A comma (or semicolon) separated list of patterns, matching the file name of the files not to upload. An excluded file is left in the output directory, whatever the ``operation``. ``exclude`` takes precedence over ``include``.
* **retry** *(optional=yes, default=0)*
        Number of additional attempts at this entry before the next entry of the list is tried (see `Fallback List and Retry`_). At most 10.
* **retry_delay** *(optional=yes, default=30)*
        Seconds between two attempts at this entry. At most 1800. ``retry`` x ``retry_delay`` must not exceed 1800 seconds.

BITS Attributes
---------------

* **delete_smb_share** *(optional=yes, default=no)*
        BITS over a ``file://`` server only. When ``true`` or ``yes``, the connection to the share is deleted at the end of the jobs (as with ``net use /del``). It should only be needed when the share is served by Samba.
* **keep_former_jobs** *(optional=yes, default=no)*
        BITS only (ignored with a warning for another method). When ``true`` or ``yes``, a run does not clear the BITS jobs and the stored credentials left by former runs. Added in 10.4.1. See :ref:`upload-bits-former-jobs` before turning it on.

REST Attributes
---------------

These attributes apply to ``method="rest"`` only. Added in 10.4.0.

.. warning::

    The REST method is new and has only been tested in a laboratory. Before relying on it, run a complete collection against your own server.

* **https_security** *(optional=yes, default="tls1.3, tls1.2[xp]")*
        The minimum TLS version: ``tls1.0``, ``tls1.1``, ``tls1.2`` or ``tls1.3``. The agent enables this version and every higher one the system supports, and never negotiates a lower one. A comma separated list may add exceptions for an old system, tagged ``[xp]`` or ``[seven]`` (for instance ``tls1.3, tls1.2[seven]``). Two whole values are also accepted: ``os-max`` (the highest version the system supports) and ``os-default`` (the system TLS policy; each connection must then negotiate TLS 1.2 or newer).
* **insecure** *(optional=yes, default=false)*
        ``true`` allows plain HTTP, TLS 1.0 and 1.1, and disables the validation of the server certificate. Without it, these configurations are refused.
* **server_cert_pin** *(optional=yes, default=none)*
        One or more certificates (PEM, or base64 DER), separated by commas or semicolons. The public key of the server certificate must match one of them. This is the way to use a self-signed server without ``insecure``. Requires an ``https`` server.
* **follow_redirects** *(optional=yes, default=false)*
        ``true`` follows HTTP redirections. The certificate pin is checked again on each new connection. A redirection is never followed with ``authscheme="AWSv4"``.
* **proxy** *(optional=yes, default=machine configuration)*
        How to reach the server:

        .. csv-table::
            :header: Value, Meaning
            :align: left
            :widths: auto

            *(attribute absent)*, "The machine-wide WinHTTP proxy configuration (``netsh winhttp``), direct when none is set."
            "Empty, ``direct`` or ``none``", "Direct connection, no proxy and no discovery."
            ``system``, "The machine-wide WinHTTP proxy, named explicitly. Required to send proxy credentials to it."
            ``wpad`` or ``auto``, "WPAD discovery. The upload is refused if no proxy can be discovered."
            ``pac:<url>`` or a URL ending in ``.pac``, "A PAC script. The upload is refused if it cannot be fetched."
            ``<host>:<port>``, "This proxy."

        Environment variables are expanded. A variable that is not defined on the host refuses the upload.
* **proxy_bypass** *(optional=yes, default=none)*
        Hosts reached without the named proxy.
* **proxy_user**, **proxy_password** *(optional=yes, default=none)*
        The account for an authenticating proxy. They require a ``proxy`` attribute and a ``proxy_authscheme``. For NTLM or Negotiate, write the user ``DOMAIN\user``.
* **proxy_authscheme** *(optional=yes, default=none)*
        ``Basic``, ``NTLM`` or ``Negotiate`` (``Kerberos`` is read as ``Negotiate``). The proxy is never answered with the account running DFIR-ORC.
* **http_header** *(optional=yes, default=none)*
        One header line, sent with every request, e.g. ``http_header="Authorization: Bearer &lt;token&gt;"``. To send several headers, use ``header`` elements.
* **access_key**, **secret_key**, **session_token**, **aws_region**, **aws_service**, **aws_clock**
        The credential and the settings of ``authscheme="AWSv4"``, see `AWS SigV4`_.

The ``upload`` attributes ``path``, ``http_method``, ``http_query`` and ``chunk_size`` are refused with ``method="rest"``: they belong to the ``rest`` elements.

.. _upload-rest-awsv4:

AWS SigV4
~~~~~~~~~

``authscheme="AWSv4"`` signs each request as an S3 server expects: AWS S3, or a compatible server such as MinIO, RustFS or SeaweedFS.

..  csv-table::
    :header: Attribute, Required, Meaning
    :align: left
    :widths: auto

    ``access_key``, yes, the access key
    ``secret_key``, yes, the secret key
    ``session_token``, no, "the session token of a temporary credential"
    ``aws_region``, yes, "the region, e.g. ``eu-west-3``"
    ``aws_service``, "no (default ``s3``)", the service name
    ``aws_clock``, "no (default ``local``)", "``server`` uses the server's time when the local clock is wrong"

* The keys are used as written: environment variables are not expanded in them. A temporary credential, with ``session_token``, avoids embedding a permanent secret.
* Write the ``path`` as plain text, e.g. a space as a space, not encoded as ``%20``.
* Redirections are not followed.
* Not available on Windows XP and 2003.

.. code:: xml

    <upload job="DFIR-ORC" method="rest"
      server="https://s3.mycorp.example"
      operation="move"
      authscheme="AWSv4"
      access_key="AKIA..." secret_key="..." aws_region="eu-west-3">
        <rest http_method="PUT" path="/orc-bucket/incoming/{upload.filename}" body="{upload.local_path}"/>
    </upload>


.. _upload-header-element:

``header`` Element
==================

*optional=yes, default=N/A*, parent element: ``upload`` or ``rest``

An HTTP header, written ``Name: Value``. In ``upload``, it is sent with every request; in ``rest``, with the requests of that step only.
A token can be sent this way, for instance ``<header>Authorization: Bearer ...</header>``.


.. _upload-rest-element:
.. _rest-element:

``rest`` Element
================

*optional=no with method="rest", default=N/A*, parent element: ``upload``

Each ``rest`` element is one HTTP request. They run in order for each uploaded file.
Exactly one of them carries a ``body``: it sends the file. The others are control requests (create a folder, ask the size already received, rename the file, ...).

Attributes
----------

* **http_method** *(optional=no, default=N/A)*
        The HTTP verb, e.g. "PUT", "POST", "PATCH", "HEAD", "MKCOL", "MOVE".
* **path** *(optional=no, default=N/A)*
        Path of the request on the server, as a template.
* **http_query** *(optional=yes, default=none)*
        Query string appended to the path, as a template, e.g. ``?start={upload.range_start}``.
* **body** *(optional=yes, default=no body)*
        The file to send, normally ``{upload.local_path}``.
* **offset** *(optional=yes, default=0)*
        Where to start in the file, e.g. ``{remote_size}`` captured by a previous step, to resume an upload.
* **chunk_size** *(optional=yes, default=the whole file in one request)*
        Sends the file in chunks of that many bytes. Required beyond 4 GB. Each chunk must be identified by ``{upload.range_start}`` in the path, the query or a header.
* **accept_status** *(optional=yes, default=any 2xx)*
        Additional HTTP status codes to treat as success, comma separated, e.g. ``404`` on a probe that legitimately finds nothing.
* **session** *(optional=yes, default=once per file)*
        ``session="once"`` runs the step only once, before the first file, instead of once per file: for a login. Cookies set by the server are kept for the following steps.

``header`` child element
------------------------

One header line, sent with this request only. Repeat the element for several headers.

``response`` child element
--------------------------

Captures a value from the server's answer to this step, for later steps to use. Each ``response`` reads exactly one of ``header``, ``form_input``, ``attribute`` or ``dav_property``.

* **name** *(optional=no, default=N/A)*
        Name of the captured value, written ``{name}`` in a later step. It cannot start with ``upload.``.
* **header** *(optional=yes, default=none)*
        Name of the response header to capture.
* **form_input** *(optional=yes, default=none)*
        Name of an HTML ``<input>`` - typically a hidden token - whose value is read from the returned page.
* **attribute** *(optional=yes, default=none)*
        Name of an HTML attribute whose value is read from the returned page, e.g. ``data-requesttoken``.

        If ``form_input`` or ``attribute`` finds nothing and no ``default`` is given, the upload stops.
* **dav_property** *(optional=yes, default=none)*
        Name of a WebDAV property read from a PROPFIND answer, e.g. ``getcontentlength``. Not available in the standard build.
* **default** *(optional=yes, default=empty)*
        Value used when the server does not return the header, property, input or attribute.

.. _form-child-element:

``form`` child element
----------------------

One field of a form sent as the request body, e.g. the password of a login form. Repeat the element for several fields.

* **field** *(optional=no, default=N/A)*
        Name of the field.
* **value** *(optional=no, default=N/A)*
        Value of the field. It may use a value captured by an earlier step, e.g. ``{rt}``.

The step must use POST, PUT or PATCH, and cannot also carry ``body``.

.. code:: xml

    <upload method="rest" server="https://share.mycorp.example" operation="copy">
        <rest http_method="GET" path="/s/SHARETOKEN" session="once">
            <response form_input="requesttoken" name="rt"/>
        </rest>
        <rest http_method="POST" path="/s/SHARETOKEN" session="once" accept_status="302,303">
            <form field="password"     value="a-scoped-share-password"/>
            <form field="requestToken" value="{rt}"/>
        </rest>
        <rest http_method="PUT" path="/public.php/dav/files/SHARETOKEN/{upload.filename}"
              body="{upload.local_path}"/>
    </upload>

The two login steps run once; the files are then sent with the session they opened. See `REST configuration examples`_ for the form login of Nextcloud.

Placeholders
------------

The following placeholders are replaced in ``path``, ``http_query``, ``body``, ``offset`` and in each ``header``:

.. csv-table::
    :header: Placeholder, Value
    :align: left
    :widths: auto

    ``{upload.local_path}``, The local path of the file
    ``{upload.filename}``, The name of the file on the server
    ``{upload.filename_base64}``, The same name encoded in base64
    ``{upload.total_size}``, The size of the file
    "``{upload.range_start}``, ``{upload.range_end}``, ``{upload.range_length}``", "The range of the current chunk on the body step, 0 on the other steps"
    ``{upload.random:<charset>:<length>[:<id>]}``, "A random string generated once per file. ``charset`` is ``hex``, ``num``, ``alpha`` or ``alnum``, ``length`` is 1 to 64."
    ``{<name>}``, A value captured by a ``response`` element

Authentication
--------------

* ``Basic`` with ``user`` and ``password``: the header is sent with every request.
* ``NTLM``, ``Kerberos`` or ``Negotiate`` with ``user`` and ``password``: the account running DFIR-ORC is never used. Without both ``user`` and ``password`` these schemes are refused.
* A token: write it in a ``header``.
* ``AWSv4``: see `AWS SigV4`_.

A request refused with 401 or 407 (and not listed in ``accept_status``) stops this ``upload`` entry: nothing else is sent with these credentials, to avoid locking the account. The files not sent are left for the next entry of the list.

Examples
--------

More examples: the `tests/RestAgent <https://github.com/DFIR-ORC/dfir-orc/tree/main/tests/RestAgent>`_ directory of the DFIR-ORC sources holds many ``upload`` configurations used to test REST uploads (plain HTTP and HTTPS, chunked and resumed uploads, WebDAV, Nextcloud, form login, proxy, fallback entries, several destinations). Its ``README.md`` describes each of them, with a small test server to receive the files.

.. warning::

    Understand each parameter before using a configuration: a wrong setting can make the upload insecure, for instance by sending the collection in clear text or to another server.

.. code:: xml

    <upload job="DFIR-ORC" method="rest"
      server="https://collect.mycorp.example"
      operation="move"
      proxy="system" proxy_authscheme="NTLM" proxy_user="MYCORP\orc-proxy" proxy_password="P@ssw0rd!"
      server_cert_pin="MIIDLDCCAhSgAwIBAgIU...">
        <rest http_method="PUT" path="/incoming/{upload.filename}" body="{upload.local_path}"
              chunk_size="1048576">
            <header>Content-Range: bytes {upload.range_start}-{upload.range_end}/{upload.total_size}</header>
        </rest>
    </upload>

A resumable upload asks the server what it already holds, then starts from there:

.. code:: xml

    <upload method="rest" server="https://collect.mycorp.example" operation="move">
        <rest http_method="HEAD" path="/incoming/{upload.filename}" accept_status="404">
            <response header="content-length" name="remote_size" default="0"/>
        </rest>
        <rest http_method="PUT" path="/incoming/{upload.filename}" body="{upload.local_path}"
              offset="{remote_size}" chunk_size="1048576">
            <header>Content-Range: bytes {upload.range_start}-{upload.range_end}/{upload.total_size}</header>
        </rest>
    </upload>


.. _rest-dialogs:

REST server dialogs
===================

The `rest <#rest-element>`_ elements describe requests, not a protocol: another server can be used by writing its own sequence of requests. These dialogs have been tested:

..  csv-table::
    :header: Dialog, Steps, Where it has been exercised
    :align: left
    :widths: auto

    "Single ``PUT``", one body step, "the reference sink, Nextcloud 35, MinIO, RustFS, SeaweedFS"
    "Chunked", "one body step with ``chunk_size``, the offset in the path, the query or a ``Content-Range`` header", the reference sink
    "Resume", "a ``HEAD`` probe capturing ``content-length`` into ``{remote_size}``, then a body step with ``offset=""{remote_size}""``", the reference sink
    "WebDAV", "``MKCOL`` (with ``accept_status=""405""``), the body step under a temporary name, then ``MOVE`` to the final name", "the reference sink, Nextcloud 35"
    "Nextcloud chunked upload v2", "``MKCOL`` the collection, ``MKCOL`` an upload directory named by ``{upload.random:...}``, one chunk ``PUT`` per ``{upload.range_start}``, then ``MOVE``", Nextcloud 35
    "S3", "one ``PUT`` per object, anonymous or signed (`AWS SigV4`_)", "MinIO, RustFS, SeaweedFS"

* A ``PUT`` replaces the file: resuming only works with a server that appends. With Nextcloud or S3, an interrupted upload starts again from the beginning.
* Chunks are named by their offset, and the server must sort them as numbers. Nextcloud 35 does.
* With S3, a file is sent in a single request, which limits it to 5 GB.

The test configurations for these servers are in ``tests/RestAgent`` of the source tree.

.. _rest-examples:

REST configuration examples
===========================

.. warning::

    These examples show the syntax. They are not equally secure: each one says what it protects and what it does not. Do not reuse one without understanding it.

The collector may run on a compromised host: its configuration, credentials included, can be read.

..  csv-table::
    :header: Question, Stronger, Weaker
    :align: left
    :widths: auto

    "Is the server authenticated?", "``server_cert_pin``, or a trusted certificate", "``insecure=""true""``, plain HTTP"
    "What can the embedded credential do?", "only write, revocable, short-lived", "anonymous write; read or delete rights"
    "Is the collection encrypted?", "a `recipient <wolf_config.html#recipient-element>`_ is configured", "no recipient"

Configure a `recipient <wolf_config.html#recipient-element>`_ with every example below.

HTTPS with a pinned certificate and a scoped account (WebDAV, Nextcloud)
------------------------------------------------------------------------

.. code:: xml

    <upload method="rest" server="https://collect.mycorp.example" operation="copy"
            authscheme="Basic" user="orc-upload" password="..."
            https_security="tls1.3, tls1.2"
            server_cert_pin="MIIDJTCCAg2gAwIBAgIU...">
        <rest http_method="MKCOL" path="/remote.php/dav/files/orc-upload/incoming/" accept_status="405"/>
        <rest http_method="PUT" path="/remote.php/dav/files/orc-upload/incoming/{upload.filename}"
              body="{upload.local_path}"/>
    </upload>

*Protects*: the server is identified by its pinned certificate, so the collection cannot be sent to another server.

*Does not protect*: the password can be read from the collector. Use an account dedicated to uploads, unable to read or delete, and disable it after the engagement.

Chunked upload into Nextcloud
-----------------------------

.. code:: xml

    <upload method="rest" server="https://collect.mycorp.example" operation="copy"
            authscheme="Basic" user="orc-upload" password="..."
            https_security="tls1.3, tls1.2"
            server_cert_pin="MIIDJTCCAg2gAwIBAgIU...">
        <rest http_method="MKCOL" path="/remote.php/dav/files/orc-upload/incoming/" accept_status="405"/>
        <rest http_method="MKCOL" path="/remote.php/dav/uploads/orc-upload/{upload.random:hex:16}"/>
        <rest http_method="PUT" path="/remote.php/dav/uploads/orc-upload/{upload.random:hex:16}/{upload.range_start}"
              body="{upload.local_path}" chunk_size="10485760"/>
        <rest http_method="MOVE" path="/remote.php/dav/uploads/orc-upload/{upload.random:hex:16}/.file">
            <header>Destination: /remote.php/dav/files/orc-upload/incoming/{upload.filename}</header>
        </rest>
    </upload>

Same protection as the previous example. Check that the file received is identical to the one collected.

S3 with a signed, scoped credential (AWS SigV4)
-----------------------------------------------

.. code:: xml

    <upload method="rest" server="https://s3.mycorp.example" operation="copy"
            https_security="tls1.3, tls1.2"
            authscheme="AWSv4" access_key="..." secret_key="..." session_token="..."
            aws_region="eu-west-3">
        <rest http_method="PUT" path="/orc-bucket/incoming/{upload.filename}" body="{upload.local_path}"/>
    </upload>

*Protects*: the credential can be revoked, and with ``session_token`` it expires on its own. Allow it only to write (``s3:PutObject``) to the upload folder.

*Does not protect*: until it expires, whoever holds the collector can write, and overwrite, in that folder: enable bucket versioning. Not available on Windows XP.

S3 with an anonymous write-only bucket
--------------------------------------

.. code:: xml

    <upload method="rest" server="https://s3.mycorp.example" operation="copy"
            https_security="tls1.3, tls1.2"
            server_cert_pin="MIIDJTCCAg2gAwIBAgIU...">
        <rest http_method="PUT" path="/orc-bucket/incoming/{upload.filename}" body="{upload.local_path}"/>
    </upload>

**Weaker than the signed form.** There is no credential, but the bucket accepts writes from **anyone who can reach it**, who can then fill it or overwrite a collection. Only acceptable if the bucket allows writing and nothing else, versioning is enabled, and the server is reachable only from the collected network. A `recipient <wolf_config.html#recipient-element>`_ is mandatory here.

Form login into a Nextcloud public share
----------------------------------------

.. code:: xml

    <upload method="rest" server="https://share.mycorp.example" operation="copy"
            https_security="tls1.3, tls1.2"
            server_cert_pin="MIIDJTCCAg2gAwIBAgIU...">
        <rest http_method="GET" path="/s/SHARETOKEN/authenticate/showshare" session="once">
            <response attribute="data-requesttoken" name="rt1"/>
        </rest>
        <rest http_method="POST" path="/s/SHARETOKEN/authenticate/showshare"
              session="once" accept_status="302,303">
            <header>requesttoken: {rt1}</header>
            <form field="password"     value="SHARE-PASSWORD"/>
            <form field="sharingToken" value="SHARETOKEN"/>
            <form field="sharingType"  value="3"/>
        </rest>
        <rest http_method="GET" path="/s/SHARETOKEN" session="once">
            <response attribute="data-requesttoken" name="rt2"/>
        </rest>
        <rest http_method="PUT" path="/public.php/dav/files/SHARETOKEN/{upload.filename}"
              body="{upload.local_path}">
            <header>requesttoken: {rt2}</header>
            <header>X-Requested-With: XMLHttpRequest</header>
            <header>Origin: https://share.mycorp.example</header>
        </rest>
    </upload>

*Protects*: no user account is embedded, and deleting the share revokes access.

*Does not protect*: the share token and password can be read from the collector. If the share lets visitors see or download its content, they give access to every collection. This was tested with a password-protected share only, and may break with a Nextcloud update.

Plain HTTP, for a laboratory only
---------------------------------

.. code:: xml

    <upload method="rest" server="http://127.0.0.1:8089" operation="copy" insecure="true">
        <rest http_method="PUT" path="/up/{upload.filename}" body="{upload.local_path}"/>
    </upload>

**Never use this on a real collection.** Nothing is encrypted and the server is not authenticated: anyone on the network path can read the collection. ``insecure="true"`` is required so this cannot happen by mistake.

Fallback List and Retry
=======================

Since 10.4.0, the ``upload`` element can be repeated. The first entry is the primary destination; each later one is a fallback, tried only when the ones before it failed.
Each entry applies its own ``operation``, ``include`` and ``exclude``. A file is uploaded once, by the first entry that works.

By default an entry gets one attempt. ``retry`` and ``retry_delay`` give it more attempts before the next entry is tried. All the attempts of one entry are made before the next entry starts.
Retries happen at the end of the collection: they resend the files of the run that this entry has not received and that are still on disk.

.. code:: xml

    <upload method="rest" server="https://primary.example.org" retry="2" retry_delay="30">
        <rest http_method="PUT" path="/up/{upload.filename}" body="{upload.local_path}"/>
    </upload>
    <upload method="filecopy" server="file://backup.example.org" path="\Collect"
            user="EXAMPLE\orc-upload" password="..." authscheme="Kerberos"/>

``include`` and ``exclude`` select **collected data**: the archives produced by the commands. The run's own files - the log, the console output, the :doc:`outline <outline>` and the :doc:`outcome <outcome>` - are not affected by these filters.

Several ``upload`` elements may be declared. They form a **fallback list**, tried in order until one succeeds, and each entry is used with its own ``operation`` and its own ``include``/``exclude``: a fallback that says ``operation="copy"`` keeps the local archive even when the first entry asked to move it, and one that excludes a file does not receive it.

The filters are per destination, in both directions: a file the first entry excludes is still offered to a later entry that accepts it. ``exclude`` says "this destination does not take that archive", not "this archive stays on the machine" - to keep a file from leaving at all, it must be excluded from every entry.

An entry that cannot be configured is skipped, as long as another entry remains usable.

.. note:: An asynchronous BITS entry hands the files to BITS: its outcome is not known while DFIR-ORC runs, it is never retried and the entries after it are always tried. Put asynchronous entries last.

When a local configuration also has ``upload`` elements, they are added at the end of the list of the WolfLauncher configuration, as further fallbacks.


.. _upload-several-destinations:

Several Destinations
====================

A list of ``upload`` elements reaches one destination. To send the collection to several destinations, each with its own fallback list, use an ``uploads`` element (added in 10.4.0).
A configuration uses either ``upload`` elements or one ``uploads`` element, not both.

.. code:: xml

    <uploads>
        <destination name="hq">
            <upload method="rest" server="https://hq1.example.org">
                <rest http_method="PUT" path="/up/{upload.filename}" body="{upload.local_path}"/>
            </upload>
            <upload method="rest" server="https://hq2.example.org" retry="2">
                <rest http_method="PUT" path="/up/{upload.filename}" body="{upload.local_path}"/>
            </upload>
        </destination>
        <destination name="nas" required="no" include="*GetThis*">
            <upload method="filecopy" server="file://nas" path="\drop"
                    user="EXAMPLE\orc-upload" password="..." authscheme="Kerberos"/>
        </destination>
    </uploads>

Destinations are served one after another, never in parallel, in the order of the configuration. Only the first one receives the archives while the collection runs; the others receive them after the collection ends.

``uploads`` attributes:

* **include**, **exclude** *(optional=yes)*: filters inherited by every destination that does not set its own.
* **delete_when_done** *(optional=yes, default=no)*: delete each local file once every required destination that wanted it confirmed it. A file sent to a BITS destination is kept, since BITS cannot confirm each file.

``destination`` attributes:

* **name** *(optional=no)*: names the destination in the log. Two destinations cannot have the same name (case insensitive).
* **required** *(optional=yes, default=yes)*: a required destination that receives nothing ends the run with a critical error; an optional one with an error.
* **artifacts** *(optional=yes, default=yes)*: whether the outline, outcome, log and console output files are sent to this destination.
* **include**, **exclude** *(optional=yes)*: filters inherited by the ``upload`` elements of this destination.

A filter is taken from the nearest level that writes it (``upload``, then ``destination``, then ``uploads``). A level that writes ``exclude`` replaces the inherited one, it does not add to it.
The outline, outcome, log and console output files ignore these filters.

``operation="move"`` is refused with more than one destination: use ``delete_when_done``.


.. _upload-identity:

Upload security
===============

.. warning:: An upload makes the collected host sign in to a server. As for any Windows program that signs in to a server, what an attacker standing in for that server gets depends on the configuration. Most of the cases below come from NTLM: on a Windows share (``filecopy``, ``bits`` with ``file://``), and over HTTP(S) only with ``authscheme`` set to ``NTLM`` or ``Negotiate``. ToolEmbed warns about most of them (see :ref:`toolembed-upload-checks`).

.. warning:: A Windows share receiving uploads must be **write only**: the upload account, or everyone for an anonymous share, must be able to create files and must not be able to read or list them. Every collected host holds what is needed to connect to the share (nothing for an anonymous share, the ``user`` and ``password`` of the configured binary otherwise). On a share that can be read, whoever has that access reads the archives of every other host.

.. csv-table::
    :header: Configuration, Threat
    :align: left
    :widths: auto

    "No ``recipient`` (or ``encrypt=""no""``)", "The archives, and the outline, outcome, log and console files, leave the host in clear text: whoever receives or intercepts them reads them."
    "Windows share without ``user`` and ``password``", "Anonymous connection (null session): the share must accept anonymous writes, so anyone on that network can write to it, and can read every archive on it unless the share is write only. Nothing proves the server is the expected one."
    "Windows share with ``user`` and ``password``, ``authscheme`` other than ``Kerberos`` (``Negotiate`` by default)", "Windows falls back to NTLM when Kerberos cannot be used: a fake server gets an NTLM response for the configured account, which it can crack offline or relay to another server."
    "Windows share with ``authscheme=""Kerberos""``, host older than Windows 11 24H2 / Server 2025", "NTLM cannot be blocked on a share by these versions: same exposure as above, with a warning."
    "``NTLM`` or ``Negotiate`` over HTTP(S) (with BITS, ``Kerberos`` means ``Negotiate``)", "An NTLM response for the configured account is sent to the server: always with ``NTLM``, with ``Negotiate`` when no Kerberos ticket is obtained for it. A fake server can crack it offline or relay it."
    "Plain HTTP, ``insecure=""true""``", "The files and the credentials can be read or altered on the network; the server is not authenticated."
    "Any ``user`` and ``password``", "The password can be read from the configured binary, and used by whoever gets a copy of it: to write to the upload location, and to read every archive on it unless it is write only."

The account an upload signs in with depends on the method and on ``user`` and ``password``. In the cases of the table below, it is not the account running DFIR-ORC (the **computer account** when it runs as SYSTEM on a domain-joined host):

.. csv-table::
    :header: Method, Without user and password, With user and password
    :align: left
    :widths: auto

    "``filecopy``, ``bits`` with ``file://``", "Anonymous connection (null session). The share must allow anonymous writes.", "The configured account."
    "``bits`` with ``http(s)://``", "Anonymous. Another ``authscheme`` is refused without an account.", "The configured account, with the configured scheme only."
    ``rest``, "Anonymous. ``Basic``, ``NTLM``, ``Kerberos`` and ``Negotiate`` are refused without an account.", "The configured account. ``authscheme`` must be set: it is not guessed."

One case is outside this table: when the session running DFIR-ORC already has a connection to the server of a Windows share, the upload goes through it, as the account of that connection.

Recommendations:

* Encrypt what is uploaded: configure at least one ``recipient`` in the :doc:`WolfLauncher configuration <wolf_config>`, so that the archives and the log, console, outline and outcome files are encrypted before they leave the host. Encryption will be required for an upload in a future version.
* Use a dedicated account with write access only to the upload location, and a long random password. The password can be read from the configured binary.
* For a share, prefer ``authscheme="Kerberos"`` and name the server by its DNS name.
* Prefer HTTPS, and ``server_cert_pin`` for a self-signed server.


.. _upload-bits-former-jobs:

BITS: Jobs of Former Runs
-------------------------

If a former job cannot be cancelled, or is still known after the wait, the upload is refused and the stored credentials are kept; the next run tries again.
A job is cancelled with a no-progress timeout of 0: if its server cannot be reached, BITS makes one attempt to delete the temporary file (``<name>-{guid}BITS.tmp``), which may then stay on the server.
A BITS job that fails while DFIR-ORC runs is cancelled and reported as a failed upload.

``keep_former_jobs="true"`` skips this cleanup. Consequences to weigh before turning it on:

* Former jobs keep running and retrying with the credential stored for their server, until they finish or BITS gives up (14 days by default).
* Without the option, a second DFIR-ORC instance started while a first one is still uploading with BITS cancels the jobs of the first one. Set ``keep_former_jobs`` on the second one if overlapping uploads are intended.
