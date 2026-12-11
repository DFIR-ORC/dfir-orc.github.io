=================================
DFIR ORC Local Configuration File
=================================

DFIR ORC can be locally configured to specify a limited set of configuration elements. Typically, those elements are the client's specific configuration options (like the upload method, priority, temporary folder, etc.). The local configuration can be specified using:


    - The ``/local=<LocalConfigFile>`` command-line option
    - A file in the same directory as DFIR ORC, with the same base name and .xml extension, e.g.:

        - ``<SomeDirectory>\\DFIR-Orc.exe``
        - ``<SomeDirectory>\\DFIR-Orc.xml``

.. _anchor-root:

The index of this sections consists in the following XML skeleton file, which features all the elements that can appear
in a real configuration file.
It is not a usable configuration, in the sense that it does not contain any attribute key or value, and can exhibit incompatible elements.
Its point is to be exhaustive from the point of view of existing usable elements.

| <`dfir-orc <#dfir-orc-element>`_ *attributes="..."*>
|      <`temporary <#temporary-element>`_> *value* <`/temporary <#temporary-element>`_>
|      <`output <#output-element>`_> *value* <`/output <#output-element>`_>
|      <`upload <#upload-element>`_ *attributes="..."* />
|      <`uploads <#upload-element>`_ *attributes="..."*> ... </uploads>
|      <`recipient <#recipient-element>`_ *attributes="..."*> *value* <`/recipient <#recipient-element>`_>
|      <`key <#key-element>`_> *value*  <`/key <#key-element>`_>
|      <`enable_key <#enable-key-and-disable-key-elements>`_> *value* <`/enable_key <#enable-key-and-disable-key-elements>`_>
|      <`disable_key <#enable-key-and-disable-key-elements>`_> *value* <`/disable_key <#enable-key-and-disable-key-elements>`_>
|      <`log <#log-element>`_ *attributes="..."*> *value* <`/log <#log-element>`_>
|      <`console <#console-element>`_ *attributes="..."*> *value* <`/console <#console-element>`_>
|      <`outline <#outline-element>`_ *attributes="..."*> *value* <`/outline <#outline-element>`_>
|      <`outcome <#outcome-element>`_ *attributes="..."*> *value* <`/outcome <#outcome-element>`_>
| <`/dfir-orc <#dfir-orc-element>`_>

.. _orc_local_config-dfir-orc-element:

``dfir-orc`` Element
====================

*optional=no, default=N/A*

Root element

Attributes
----------

* **priority** *(optional=yes, default=normal)*
        Configures Windows process (and thread) priority class. Available values for this attribute are: Low, Normal & High.
* **powerstate** *(optional=yes, default=unmodified power state)*
        Configures DFIR ORC's main thread power state to optionally prevent the system from going to sleep when DFIR ORC is running. Allowed value is a comma separated list of

        * SystemRequired
        * Displayrequired
        * UserPresent
        * AwayMode.

        When only looking to prevent sleep, recommended value for this option is SystemRequired,AwayMode.
        More information on power states: https://docs.microsoft.com/en-us/windows/desktop/api/winbase/nf-winbase-setthreadexecutionstate
* **MultipleInstance** *(optional=yes, default=false)*
        ``true`` allows DFIR-ORC to run while another instance is running. See the ``wolf`` element of the :doc:`WolfLauncher configuration <wolf_config>`.
* **InstanceId** *(optional=yes, default=dfir-orc-instance)*
        Name used to detect another running instance.

`Back to Root <#anchor-root>`_

.. _orc_local_config-temporary-element:

``temporary`` Element
=====================

*optional=yes, default=%temp%*, `parent element: dfir-orc <#dfir-orc-element>`_

This element configures the location of temporary files created by the tool. The inner text of this element contains the name of the folder. Environment variables will be substituted.

Attributes
----------

None

Example
-------

.. code:: xml

  <temporary>%Temp%\WorkingTemp</temporary>

`Back to Root <#anchor-root>`_

.. _orc_local_config-output-element:

``output`` Element
==================

*optional=no, default='.'*, `parent element: dfir-orc <#dfir-orc-element>`_

This element configures the folder where the various archives will be created. A local drive or a remote SMB share can be specified (in the latter, the upload syntax should be privileged to reduce network congestion). Environment variables will be substituted.

Attributes
----------

None

Example
-------

.. code:: xml

  <output>%Temp%</output>


`Back to Root <#anchor-root>`_


.. _orc_local_config-upload-element:

``upload`` Element
==================

*optional=yes, default=no upload*, `parent element: dfir-orc <#dfir-orc-element>`_

The upload element is used to configure an optional upload of the archives and of the log, console, outline and outcome files.
Its attributes, the ``rest`` method, the ``uploads`` element and the security rules are described in :doc:`upload`.

The ``upload`` elements of a local configuration are added after those of the WolfLauncher configuration, as further fallbacks.
A configuration that combines ``upload`` elements and an ``uploads`` element, in one file or across the two files, is refused.

Example
-------

.. code:: xml

    <upload job="DFIR-ORC" method="BITS"
      server="https://MyBits.MyOrg.com"
      path="upload"
      user="MyORG\BITSUploadClient" password="P@ssw0rd!"
      operation="move"
      include="DFIR-ORC_*_Hives.7z" />

`Back to Root <#anchor-root>`_

.. _orc_local_config-recipient-element:

``recipient`` Element
=====================

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

The recipient element is used to create the list of recipients able to open the enveloped CMS archives. It basically consists of a list of encoded certificates. This element is used to add a recipient's certificate to the list of possible recipients for individual archives. This element implies encryption of the archives specified in its compulsory archive attribute.

Since 10.4.0, a recipient also implies the encryption of the log, console, outline and outcome files (see the :ref:`WolfLauncher configuration <wolf_config-run-artifacts>`).

Attributes
----------

* **name** *(optional=no, default=N/A)*
        Name of the recipient
* **archive** *(optional=no, default=Does not encrypt any archive)*
        Comma separated list of archive keyword specs to match against archive names. Specifies one or more archives encrypted in a CMS PKCS#7 message (cf http://tools.ietf.org/html/rfc2315 )

        It selects archives only: the outline, outcome, log and console output are encrypted for every recipient (see :ref:`Decrypting a collection <wolf_config-decrypting-files>`).

Example
-------

.. code:: xml

  <recipient name='certfr' archive='*' >
    -----BEGIN CERTIFICATE-----
    MIIC7TCCAdmgAwIBAgIQR5AF92Ti8qtEwuT3PMVrJzAJBgUrDgMCHQUAMBIxEDAO
    BgNVBAMTB0NFUlQtRlIwHhcNMDQxMjMxMjIwMDAwWhcNMTQxMjMxMjIwMDAwWjAS
    MRAwDgYDVQQDEwdDRVJULUZSMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKC
    AQEAiufyRATXw5Kc/DUcEr/5nNygcbluyS5gkUd1pGaUqKHMSMEVOBzYqcvq3cMw
    4shAL3TSgYdoOJaLG4ErvyRU87fWYRcwiHzGdFg89E3pBEWnyV3j3fR0fVB5t3MD
    jbooTGI/qQGl1l3MZ+bOiHkYcIG50R5343VT5vjRLmPv16iopGczLXKkNFxN480f
    BnCF8HcJesFiMIDUI+d9OWpLJNDSCerouMr75HVD47+gBKKgH2PrxWozk2L6R9gQ
    l8/6xzM4VKiNt4BTGfChG8AnO8sJzPETjJaDXrIGaYVLxU4OxFh/a9x61dlM/5A/
    TASXpLhXrsi+ib3YLLl+pNh+aQIDAQABo0cwRTBDBgNVHQEEPDA6gBD47GaJKs91
    qsThQIQ7f8Y5oRQwEjEQMA4GA1UEAxMHQ0VSVC1GUoIQR5AF92Ti8qtEwuT3PMVr
    JzAJBgUrDgMCHQUAA4IBAQBgvEE7qyLVV+Y5B0sR5VuPmfeqakOxBxLmb8VoTNKn
    /7ai1XwtJeWD1vumKx5Q29GiUfVhvBgn0zhjM5syVDFCqEcp+eu6l2XbN8uvllCY
    daTOT/9UylLxu1L/epiWiYtqRZOO/9i1fyqrkguIww7EjXXT3ybL5U/BakEC2Yg5
    6vUoxbo2EbA1UoMWurRxYNYxyFfHpvBYXFf4uDaAFIVMtEgH5VkKyM3Kj2hi/PJH
    /a30ndTWVSY/82hoRGCa+SkevR5VbDsxTqHtEHys4K+ETVTNXp29HwG+1YG7BTTc
    4VdFRqUm7e3o6VUArFar8I01oHiHzqKJiu1Omm2Fkmc1
    -----END CERTIFICATE-----
  </recipient>


`Back to Root <#anchor-root>`_

.. _orc_local_config-key-element:

``key`` Element
===============

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

The key element allows to select only specific commands to be executed or archives to be generated. All non-matching keywords or archives are not executed or generated. This element is exclusive with ``enable_key`` and ``disable_key``.

Attributes
----------

None

Example
-------


.. code:: xml

  <dfir-orc>
    <key>ORC_Quick</ key>
    <key>GetRam_winpmem1,Flashback</key>
  </dfir-orc>


`Back to Root <#anchor-root>`_

.. _orc_local_config-enable-key-and-disable-key-elements:

``enable_key`` and ``disable_key`` Elements
===========================================

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

The ``enable_key`` element will enable an optional archive or command (cf. `archive element <wolf_config.html#the-archive-element>`_ , `command element <wolf_config.html#command-element>`_).
The ``disable_key`` element will disable an archive generation or command execution. Elements ``enable_key`` and ``disable_key`` can be combined and repeated. All ``enable_key`` elements take effect before the ``disable_key`` elements. Keywords are case insensitive. The data in the element can be a comma separated list of keywords.

Attributes
----------

None

Example
-------


.. code:: xml

  <dfir-orc>
      <disable_key>DFIR-ORC_Detail</disable_key>
      <enable_key>GetRam_winpmem1</enable_key>
  </dfir-orc>

`Back to Root <#anchor-root>`_


.. _orc_local_config-log-element:

``log`` Element
===============

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

The log element can be used to create an optional log file of DFIR-ORC execution. This file is uploaded when an upload is configured, unless ``upload="no"`` is set.

The log message are passing through "sinks" like 'console' or 'file'. To configure log output a sink must be specified.

.. _orc_local_config-run-artifact-switches:

Attributes
----------

These two attributes are read on the `log <#log-element>`_, `console <#console-element>`_, `outline <#outline-element>`_ and `outcome <#outcome-element>`_ elements of a local configuration, and **override the embedded configuration**, which is read before it. They are described once here.

* **encrypt** *(optional=yes, default=the embedded configuration's choice)*
        Set it to "no" to keep this file in clear text, even though the collection has a `recipient <#recipient-element>`_ and the embedded configuration encrypts it.
* **upload** *(optional=yes, default=the embedded configuration's choice)*
        Set it to "no" to keep this file on the host: it is still written, and encrypted as ``encrypt`` says, but it is not sent to any `upload <#upload-element>`_.

Both attributes only ever turn something **off**. ``encrypt="yes"`` in a local configuration cannot re-encrypt a file the embedded configuration left in clear text, and ``upload="yes"`` cannot send one it kept on the host: a local configuration lowers what the collection was built to do and never raises it. Only "no", "false" or "0" turns a switch off; any other value is read as yes and therefore changes nothing.

To *add* encryption locally, declare a `recipient <#recipient-element>`_ instead: these four files are encrypted for every recipient, including one declared here.

Each file that a local configuration takes out of the envelope the embedded configuration set up is named in the run's own log, at warning level (``Local configuration keeps the outcome in clear text``). A collection's own record leaving the host in clear text is a legitimate operator decision, but it should be visible as one, the way :doc:`ToolEmbed <ToolEmbed>` reports clear text output at embedding time.

.. code:: xml

    <dfir-orc>
        <log encrypt="no"/>
        <console encrypt="no"/>
        <outline encrypt="no"/>
        <outcome encrypt="no"/>
    </dfir-orc>

Sinks
-----

``Console`` sink element, ``/log:console,...`` Option
------------------------------------------------------

*optional=yes, default=N/A*, `parent element: log`

``level`` Attribute, ``/log:console,level=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=critical*, `parent element: console`

Log level is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical'.

``backtrace`` Attribute, ``/log:console,backtrace=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=off*, `parent element: console`

Specify a log level which will trigger a log backtrace which will contain logs up to level 'debug'.

Value is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical', off.

``File`` sink element, ``/log:file,...`` Option
------------------------------------------------

*optional=yes, default=N/A*, `parent element: log`

The logging can be written to the file at the end of the tool execution.
This implies that tool progress cannot be followed from log file using "tail

``level`` Attribute, ``/log:file,level=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=info*, `parent element: file`

Log level is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical'.

``backtrace`` Attribute, ``/log:file,backtrace=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=error*, `parent element: file`

Specify a log level which will trigger a log backtrace which will contain logs up to level 'debug'.

Value is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical', off.


``output`` Element, ``/log:file,output=Path>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=N/A*, `parent element: file`

Path to the log file. Patterns are supported as with archive element (cf `archive element <#the-archive-element>`_).

``Syslog`` sink element, ``/log:syslog,...`` Option
----------------------------------------------------

*optional=yes, default=N/A*, `parent element: log`

Redirect high level logs to a syslog server.

**Currently 'syslog' use is restricted to WolfLauncher**.

``level`` Attribute, ``/log:syslog,level=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=info*, `parent element: syslog`

Log level is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical'.

``backtrace`` Attribute, ``/log:syslog,backtrace=<Level>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=off*, `parent element: syslog`

Specify a log level which will trigger a log backtrace which will contain logs up to level 'debug'.

Value is one of 'trace', 'debug', 'info' 'error', 'warning', 'critical', off.

``host`` Attribute, ``/log:syslog,host=<ip4_or_ip6>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=no, default=N/A*, `parent element: syslog`

Address of the syslog server

``port`` Attribute, ``/log:syslog,port=<port>,...`` Option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*optional=yes, default=514*, `parent element: syslog`

Port of the syslog server.

Example
--------

.. code:: xml

    <log>
        <console level="critical" backtrace="off"></console>
        <file level="error" backtrace="error">
            <output disposition="truncate">ORC_{SystemType}_{FullComputerName}_{TimeStamp}.dev.log</output>
        </file>
        <syslog>
            <host>127.0.0.1</host>
            <port>514</port>
        </syslog>
    </log>

.. code:: bat

    dfir-orc.exe \
        /log:console,level=critical,backtrace=off \
        /log:file,level=debug,backtrace=error,output="dfir-orc.log" \
        /log:syslog,host=127.0.0.1,port=514 ...

`Back to Root <#anchor-root>`_


.. _orc_local_config-console-element:

``console`` Element
===================

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

Overrides the console output file - the tee of what the collection printed - configured by the :ref:`console element <wolf_config-console-element>` of the embedded configuration.

Attributes
----------

``encrypt`` and ``upload``, described under :ref:`the log element <orc_local_config-run-artifact-switches>`.

Example
-------

.. code:: xml

    <console encrypt="no">
        <output>ORC_{SystemType}_{FullComputerName}_{TimeStamp}_console.txt</output>
    </console>

`Back to Root <#anchor-root>`_


.. _orc_local_config-outline-element:

``outline`` Element
===================

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

Overrides the :doc:`outline <outline>` file configured by the embedded configuration: where it is written, whether it is encrypted and whether it is uploaded. The inner text is the path, and supports the same patterns as an archive name; with no inner text the element carries only its attributes and the path configured at embedding time is kept.

Attributes
----------

``encrypt`` and ``upload``, described under :ref:`the log element <orc_local_config-run-artifact-switches>`.

Example
-------

.. code:: xml

    <outline encrypt="no">outline.json</outline>

`Back to Root <#anchor-root>`_


.. _orc_local_config-outcome-element:

``outcome`` Element
===================

*optional=yes, default=N/A*, `parent element: dfir-orc <#dfir-orc-element>`_

Overrides the :doc:`outcome <outcome>` file configured by the embedded configuration, exactly as `outline <#outline-element>`_ does for the outline.

Attributes
----------

``encrypt`` and ``upload``, described under :ref:`the log element <orc_local_config-run-artifact-switches>`.

Example
-------

.. code:: xml

    <outcome encrypt="no">outcome.json</outcome>

`Back to Root <#anchor-root>`_
