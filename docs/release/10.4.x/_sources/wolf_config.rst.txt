.. _wolf_config-ref:

=========================================
WolfLauncher Configuration File
=========================================


.. _Anchor-root:

The index of this section consists in the following XML skeleton file, which features all the elements that can appear in a real configuration file.

It is not a usable configuration, in the sense that it does not contain any attribute key or value, and **can exhibit incompatible elements**.
Its point is to be exhaustive from the point of view of existing usable elements.


| <`wolf <#wolf-element>`_ attributes="..." >
|    <`log <#log-element>`_ attributes="..." > *value* </log>
|    <`console <#console-element>`_ attributes="..." > *value* </console>
|    <`outline <#outline-element>`_ attributes="..." > > *value* </outline>
|    <`outcome <#outcome-element>`_ attributes="..." > > *value* </outcome>
|    <`recipient <#recipient-element>`_ attributes="..."> *value* </recipient>
|    <`upload <#upload-element>`_ *attributes="..."* />
|    <`uploads <#upload-element>`_ *attributes="..."* > ... </uploads>
|    <`archive <#the-archive-element>`_ attributes="...">
|        <`restrictions <#restrictions-element>`_ attributes="..." />
|        <`command <#command-element>`_ attributes="..." >
|          <`execute <#execute-element>`_ attributes="..." />
|          <`input <#input-element>`_ attributes="..." />
|          <`output <#output-element>`_ attributes="..." />
|          <`argument <#argument-element>`_ attributes="..." />
|        <`/command <#command-element>`_>
|    <`/archive <#the-archive-element>`_>
| <`/wolf <#wolf-element>`_>

.. _wolf_config-wolf-element:

``wolf`` Element
================

*optional=no, default=N/A*

Root element.

Attributes
-----------

* **childdebug** *(optional=yes, default=off)*
        Enables (or disables) the command engine to attach as a debugger to all created processes. Upon unhandled exceptions (i.e. application crashes), the command engine will capture the memory dump of the faulty process. This memory dump will then be collected to enable the analysis of the crash.
* **command_timeout** *(optional=yes, default=3 hours)*
        Configures the time (in minutes) the engine will wait for the last command(s) to complete. Upon timeout, the command engine will stop, kill any pending process and move on with archive completion.
* **archive_timeout** *(optional=yes, default=5 minutes)*
        Configures the time (in minutes) the engine will wait for the archive to complete. Upon timeout, this archive will be canceled.
* **werdontshowui** *(optional=yes, default=WER UI will appear)*
        Configures Windows Error Reporting to prevent blocking UI in case of a crash during DFIR ORC execution. WER previous configuration is restored at the end of DFIR ORC execution.
* **MultipleInstance** *(optional=yes, default=false)*
        By default, DFIR-ORC refuses to start while another instance is running on the host (a critical error is logged). ``true`` allows it. An offline collection (``/offline``) is always allowed to run beside another instance. Added in 10.3.0. See also the ``/MultipleInstance`` :doc:`command-line option <cli_options>`.
* **InstanceId** *(optional=yes, default=dfir-orc-instance)*
        Name of the system object used to detect another running instance. Instances with different identifiers do not see each other.

`Back to Root <#anchor-root>`_

.. _wolf_config-log-element:

``log`` Element
===============

*optional=yes, default=N/A*, `parent element: wolf <#wolf-element>`_

The log element can be used to create an optional log file of DFIR-ORC execution. This file is uploaded when an upload is configured, and encrypted when a ``recipient`` is configured, unless the element carries ``upload="no"`` or ``encrypt="no"`` (see :ref:`wolf_config-run-artifacts`).

The log message are passing through "sinks" like 'console' or 'file'. To configure log output a sink must be specified.

Attributes
-----------

* **encrypt** *(optional=yes, default=yes)*
        When a `recipient <#recipient-element>`_ is configured, the log file is compressed and encrypted for it like an archive, and gains a ``.7z.p7b`` suffix. Set it to "no" to keep the log in clear text.

        The log is encrypted **once closed**, not as it is written: a CMS envelope has to be complete to be decrypted, so encrypting on the fly would make the log of an interrupted collection unreadable. It therefore stays readable on the host while the collection runs, and the clear text file is removed once the encrypted one exists.
* **upload** *(optional=yes, default=yes)*
        Set it to "no" to keep the log file on the host: it is still written, and encrypted as ``encrypt`` says, but it is not sent to any `upload <#upload-element>`_. An upload's ``include``/``exclude`` filters do not apply to the log, so this attribute is the only way to keep it from leaving the machine.

``Console`` sink element
-------------------------

*optional=yes, default=N/A*, `parent element: log <#log-element>`_

Attributes
~~~~~~~~~~~

* **level** *(optional=yes, default=critical)*
        Log level, one of 'trace', 'debug', 'info' 'error', 'warning', 'critical'.

* **backtrace** *(optional=yes, default=off)*
        Specify a log level which will trigger a log backtrace which will contain logs up to level 'debug'. Can also have the value 'off'.

``File`` sink element
----------------------

*optional=yes, default=N/A*, `parent element: log <#log-element>`_

Attributes
~~~~~~~~~~~

* **level** *(optional=yes, default=info)*
        Log level, one of 'trace', 'debug', 'info' 'error', 'warning', 'critical'.

* **backtrace** *(optional=yes, default=error)*
        Specify a log level which will trigger a log backtrace which will contain logs up to level 'debug'. Can also have the value 'off'.

``output`` Element
~~~~~~~~~~~~~~~~~~~

*optional=yes, default=N/A*, `parent element: file`

Path to the log file. Patterns are supported as with archive element (cf `archive element <#the-archive-element>`_).

Example
--------

.. code:: xml

    <log>
        <console level="critical" backtrace="off"></console>
        <file level="error" backtrace="error">
            <output disposition="truncate">ORC_{SystemType}_{FullComputerName}_{TimeStamp}.dev.log</output>
        </file>
    </log>

`Back to Root <#anchor-root>`_


.. _wolf_config-console-element:

``console`` Element
===================

*optional=yes, default=no console output file*, `parent element: wolf <#wolf-element>`_

With a configurated Orc in can be convenient to capture console output to a file but keeping console output visible. This elements is complementary to the usual logs as it is intended to be as human readable as possible.

Attributes
-----------

* **encrypt** *(optional=yes, default=yes)*
        When a `recipient <#recipient-element>`_ is configured, the console output file is compressed and encrypted for it like an archive, and gains a ``.7z.p7b`` suffix. Set it to "no" to keep it in clear text. As with the log, it is encrypted once closed rather than as it is written.
* **upload** *(optional=yes, default=yes)*
        Set it to "no" to keep the console output file on the host: it is still written, and encrypted as ``encrypt`` says, but it is not sent to any `upload <#upload-element>`_. An upload's ``include``/``exclude`` filters do not apply to it.

``output`` Element
-------------------

*optional=yes, default=N/A*, `parent element: console`

Path to the console output file. Patterns are supported as with archive element (cf `archive element <#the-archive-element>`_).

Example
--------

.. code:: xml

    <console>
        <output>ORC_{SystemType}_{FullComputerName}_{TimeStamp}.log</output>
    </console>

.. code:: bat

        .\DFIR-Orc.exe /console:output=ORC_W7_COMPUTER_1010.log


`Back to Root <#anchor-root>`_


``outline`` Element
===================

*optional=yes, default=no outline file*, `parent element: wolf <#wolf-element>`_

The :doc:`outline <outline>` element can be used to create an optional json file of DFIR ORC execution's context.
This file is uploaded when an upload is configured, and encrypted when a ``recipient`` is configured (see :ref:`wolf_config-run-artifacts`).

Attributes
----------

* **name** *(optional=no, default=N/A)*
        Base file name of the outline file. The same patterns can be used as in the archive file names (cf `archive element <#the-archive-element>`_).

        The following patterns will be automatically substituted:

        ..  csv-table::
            :header: Pattern, Description
            :align: left
            :widths: auto

            {ComputerName}, NetBIOS computer name
            {FullComputerName},Fully qualified DNS name of physical computer (per GetComputerNameEx())
            {TimeStamp}, The current date and time in the following form: YYYYMMDD_HHMMSS
            {SystemType},"The Windows edition type running on this computer: WorkStation, Server, DomainController"

* **disposition** *(optional=yes, default=append)*
        Specifies if the outline file should:

        * be appended to an existing file -> use "append"
        * be created as a new file (and logging should fail if file exists) -> use "create_new"
        * truncate any existing file or create a new file -> use "truncate"
* **encrypt** *(optional=yes, default=yes)*
        When a `recipient <#recipient-element>`_ is configured, the outline is written compressed and encrypted for it like an archive, at the configured name with a ``.7z.p7b`` suffix, and nothing is written to the clear text name. Set it to "no" to keep the json in clear text.
* **upload** *(optional=yes, default=yes)*
        Set it to "no" to keep the outline on the host: it is still written, and encrypted as ``encrypt`` says, but it is not sent to any `upload <#upload-element>`_. An upload's ``include``/``exclude`` filters do not apply to it.

Example
--------

.. code:: xml

  <outline disposition='truncate' >DFIR-ORC\_{SystemType}_{ComputerName}.json</outline>

`Back to Root <#anchor-root>`_


``outcome`` Element
===================

*optional=yes, default=no outcome file*, `parent element: wolf <#wolf-element>`_

The :doc:`outcome <outcome>` element can be used to create an optional json file of DFIR ORC execution's summary.
This file is uploaded when an upload is configured, and encrypted when a ``recipient`` is configured (see :ref:`wolf_config-run-artifacts`).

Attributes
----------

* **name** *(optional=no, default=N/A)*
        Base file name of the outcome file. The same patterns can be used as in the archive file names (cf `archive element <#the-archive-element>`_).

        The following patterns will be automatically substituted:

        ..  csv-table::
            :header: Pattern, Description
            :align: left
            :widths: auto

            {ComputerName}, NetBIOS computer name
            {FullComputerName},Fully qualified DNS name of physical computer (per GetComputerNameEx())
            {TimeStamp}, The current date and time in the following form: YYYYMMDD_HHMMSS
            {SystemType},"The Windows edition type running on this computer: WorkStation, Server, DomainController"

* **disposition** *(optional=yes, default=append)*
        Specifies if the outcome file should:

        * be appended to an existing file -> use "append"
        * be created as a new file (and logging should fail if file exists) -> use "create_new"
        * truncate any existing file or create a new file -> use "truncate"
* **encrypt** *(optional=yes, default=yes)*
        When a `recipient <#recipient-element>`_ is configured, the outcome is written compressed and encrypted for it like an archive, at the configured name with a ``.7z.p7b`` suffix, and nothing is written to the clear text name. Set it to "no" to keep the json in clear text.
* **upload** *(optional=yes, default=yes)*
        Set it to "no" to keep the outcome on the host: it is still written, and encrypted as ``encrypt`` says, but it is not sent to any `upload <#upload-element>`_. An upload's ``include``/``exclude`` filters do not apply to it.

Example
--------

.. code:: xml

  <outcome disposition='truncate' >DFIR-ORC\_{SystemType}_{ComputerName}.json</outcome>

`Back to Root <#anchor-root>`_

.. _wolf_config-run-artifacts:

Encryption and Upload of the Log, Console, Outline and Outcome Files
====================================================================

The ``log``, ``console``, ``outline`` and ``outcome`` elements accept two attributes, both ``yes`` by default. Only ``no`` (or ``false``, or ``0``) changes them.

* **encrypt** *(optional=yes, default=yes)*
        Since 10.4.0, when at least one ``recipient`` is configured, these files are encrypted like a command archive: the file is put in a 7z archive inside a CMS message, and its name gains ``.7z.p7b`` (for instance ``Outcome.json.7z.p7b``). They are encrypted for every configured recipient, whatever its ``archive`` attribute. ``encrypt="no"`` keeps the file in clear text.
* **upload** *(optional=yes, default=yes)*
        ``upload="no"`` keeps the file out of the upload. Added in 10.4.0.

.. note:: When a recipient is configured, a tool reading the outcome or the outline after a collection must first decrypt it (for instance with orc-decrypt).

The log file and the console output file are encrypted once they are closed, so they stay readable on the host while the collection runs.

A :doc:`local configuration file <orc_local_config>` can turn ``encrypt`` and ``upload`` off for these files, never on. A warning is logged when it leaves a file in clear text.

Example
-------

.. code:: xml

  <outcome encrypt="no" upload="no">DFIR-ORC_{SystemType}_{ComputerName}_Outcome.json</outcome>

`Back to Root <#anchor-root>`_

.. _wolf_config-recipient-element:


``recipient`` Element
=====================

*optional=yes, default=N/A,* `parent element: wolf <#wolf-element>`_

The recipient element is used to create the list of recipients able to open the CMS enveloped archives. It basically consists of a list of encoded certificates.

Since 10.4.0, any recipient also encrypts the log, console, outline and outcome files (see :ref:`wolf_config-run-artifacts`).

Attributes
-----------

* **name** *(optional=no, default=N/A)*
        Name of the recipient
* **archive** *(optional=no, default=N/A)*
        Comma separated list of archive keyword specs to match against archive names. Specifies one or more archives encrypted in a CMS PKCS#7 message (cf http://tools.ietf.org/html/rfc2315).

        It selects archives only: the outline, outcome, log and console output are encrypted for every recipient (see `Decrypting a collection`_).

Example
--------

.. code:: xml

  <recipient name='certfr' archive='*' >
    -----BEGIN CERTIFICATE-----
      ... value ...
    -----END CERTIFICATE-----
  </recipient>

.. _wolf_config-decrypting-files:

.. _wolf_config-decrypting-archives:

Decrypting a collection
-----------------------

Encrypted files are decrypted with `orc-decrypt <https://github.com/DFIR-ORC/orc-decrypt>`_ and the private key of a configured recipient. Point it at the directory where the collection was retrieved: it decrypts every ``.p7b`` file found there and in its subdirectories into the output directory, where each file keeps its name without the ``.p7b`` suffix. Every decrypted file is a ``7z`` archive, extracted with 7-Zip: ``outcome.json.7z`` holds ``outcome.json``, just as ``Hives.7z`` holds the collected hives.

.. code:: shell

  orc-decrypt -k recipient.key --output-dir ./decrypted ./collection
  7z x ./decrypted/outcome.json.7z

A recipient only opens what was encrypted for it: the archives its ``archive`` attribute matches, and the outline, outcome, log and console output, which are encrypted for every recipient. Read the summary line ``Finished processing N archives ... X failed, Y succeeded``: a file that could not be decrypted is reported there and in the log, but it does not change the exit code of ``orc-decrypt``.

``orc-decrypt`` relies on ``unstream``, built from the same repository (see its README). If ``unstream`` is not in the ``PATH``, give its location with ``--unstream-path``.

``-k`` expects a PEM private key without password protection. When the recipient's key is held in a ``.pfx``/``.p12`` file, for instance exported from the Windows certificate store, extract it first:

.. code:: shell

  openssl pkcs12 -in recipient.pfx -nocerts -nodes -out recipient.key

If OpenSSL 3 reports an unsupported algorithm while reading an older ``.pfx``, add ``-legacy``. ``recipient.key`` is then an unprotected private key: keep it on the analysis workstation only.

Encrypting and uploading independently
--------------------------------------

Whether the outline, the outcome, the log and the console output are encrypted and whether they are uploaded are two separate choices, made on its own element with ``encrypt`` and ``upload``. In this example the outline and the log are encrypted but stay on the host, while the outcome and the console output are uploaded in clear text next to the encrypted archive:

.. code:: xml

  <recipient name="analyst" archive="*">
    -----BEGIN CERTIFICATE-----
      ... value ...
    -----END CERTIFICATE-----
  </recipient>

  <outline disposition="truncate" upload="no">outline.json</outline>
  <outcome disposition="truncate" encrypt="no">outcome.json</outcome>

  <log upload="no">
    <file level="debug"><output disposition="truncate">wolf.log</output></file>
  </log>

  <console encrypt="no">
    <output>console.log</output>
  </console>

The host keeps ``outline.json.7z.p7b``, ``outcome.json``, ``wolf.log.7z.p7b``, ``console.log`` and the archive; the upload destination receives only ``outcome.json``, ``console.log`` and the archive.

`Back to Root <#anchor-root>`_

.. _wolf_config-upload-element:


``upload`` Element
==================

*optional=yes, default=N/A,* `parent element: wolf <#wolf-element>`_

The upload element is used to configure an optional upload of the archives and of the log, console, outline and outcome files.
It is fully described in :doc:`upload`. In short:

* ``method`` is ``filecopy`` (Windows share), ``bits`` (BITS, to a share or to an HTTP(S) server) or ``rest`` (HTTP(S) requests described by ``rest`` elements, added in 10.4.0).
* Since 10.4.0, the element can be repeated: the first entry is the primary destination and each later one a fallback. An ``uploads`` element sends the collection to several destinations.
* Without ``user`` and ``password``, an upload to a share or a BITS upload over HTTP(S) is anonymous (see :ref:`upload-identity`).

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

.. _the-archive-element:

.. _wolf_config-archive-element:

``archive`` Element
===================

*optional=no, default=N/A,* `parent element: wolf <#wolf-element>`_

The archive element specifies the archives to be created during the execution of ``DFIR-Orc.exe WolfLauncher``.

Attributes
-----------

* **name** *(optional=no, default=N/A)*
        Configures the name of the archive

        The following patterns will be automatically substituted:

        ..  csv-table::
            :header: Pattern, Description
            :align: left
            :widths: auto
    
            {ComputerName}, NetBIOS computer name
            {FullComputerName},Fully qualified DNS name of physical computer (per GetComputerNameEx())
            {TimeStamp}, The current date and time in the following form: YYYYMMDD_HHMMSS
            {SystemType},"The Windows edition type running on this computer: WorkStation, Server, DomainController"

        The computer names can be set by the ``/Computer`` and ``/FullComputer`` options, or inherited from the ``DFIR-OrcComputer`` and ``DFIR-OrcFullComputer`` environment variables. Since 10.4.1, a character invalid in a file name (a path separator, for instance) is replaced by ``_``, and a name made of dots only is replaced by the real computer name, so that an archive cannot be placed outside its directory.

* **keyword** *(optional=no, default=N/A)*
        Uniquely identifies this archive
* **concurrency** *(optional=no, default=N/A)*
        Configures the number of concurrent executions
* **optional** *(optional=yes, default=archive is generated)*
        Marks an archive as optional (i.e. not generated by default)
* **repeat** *(optional=no, default=Once)*
        Configures the behavior of the engine upon rerun. Permitted values are:

        * CreateNew: a new archive is created each time ``DFIR-Orc.exe`` is run, with names suffixed by _1.7z, _2.7z, etc. An alternative is to use the {TimeStamp} pattern in the archive name.
        * Overwrite: previous archives are overwritten by new executions of ``DFIR-Orc.exe``.
        * Once: if the target file already exists (and is not empty), then this archive is skipped.

        .. note:: This is also taken into account when associated with the upload functionality. The archive is skipped on the destination's account only when the destination holds the **whole** file: its size is compared with the local archive, and a copy that is merely present but shorter is a partial upload, so the set carries on and the archive is offered to the upload list again - the first entry, then the fallback candidates. When no local archive remains to compare against, a file on the destination is taken as complete: only a full upload deletes the local copy (``operation="move"``), and a transfer that sent nothing keeps it.
* **compression** *(optional=yes, default=normal)*
        Configures the compression level used by the compression engine (7zip & zip only). Values can be: None, Fastest, Fast, Normal, Maximum, Ultra.
* **command_timeout** *(optional=yes, default=3 hours)*
        Per archive, override the global configured time (in minutes) the engine will wait for the last command(s) to complete. Upon timeout, the command engine will stop, kill any pending process and move on with archive completion.
* **archive_timeout** *(optional=yes, default=5 minutes)*
        Per archive, override the global configured time (in minutes) the engine will wait for the archive to complete. Upon timeout, this archive will be canceled.
* **physicalmemory** *(optional=yes, default=none)*
        Per archive condition, do not execute commands if installed memory does not match (ex: "lt32GB" will trigger only if system has less than 32GB)
* **diskfree** *(optional=yes, default=none)*
        Per archive periodic check, stop commands execution if disk free space requirement is not satisfied anymore (ex: "10GB")
* **childdebug** *(optional=yes, default=false)*
        Per archive, sets if the child process should be under the control of a debugger when running. If so, a mini dump file will be created if a crash occurs. If set to "no", explicitly disables the debugger, any other value activates the debugger. Please note that this setting is overridden by command line option or attribute attached to the wolf element.

Example
--------

.. code:: xml

  <archive name='Quick\_{ComputerName}.7z' keyword='Basic' concurrency='2' repeat='Overwrite' >
    <restrictions JobMemoryLimit='3G' JobCPULimit='30' ProcessMemoryLimit='1G'
        ElapsedTimeLimit='360' ProcessCPULimit='10' />
      ...
  </archive>

`Back to Root <#anchor-root>`_

``restrictions`` Element
========================

*optional=yes, default=N/A,* `parent element: wolf <#wolf-element>`_

This element configures the Windows job controlling the execution of subprocesses. Limits are set to the resources processes can consume. When a limit is reached, all remaining processes in the job will be terminated and the available output files will be collected into the archive.

Attributes
-----------

* **JobMemoryLimit** *(optional=yes, default=unlimited)*
        Memory limit (working set) which the processes created can collectively commit. Can be expressed with multipliers (K,M,G). Example 3G for 3GB.
* **ProcessMemoryLimit** *(optional=yes, default=unlimited)*
        Memory limit (working set) which the processes created can individually commit. Can be expressed with multipliers (K,M,G). Example 3G for 3GB.
* **ElapsedTimeLimit** *(optional=yes, default=unlimited)*
        Elapsed time (in minutes) the complete execution of the commands involved in this archive can take.
* **JobCPULimit** *(optional=yes, default=unlimited)*
        Limits the amount of CPU time which processes in the job can collectively consume before being stopped (in minutes).
* **ProcessCPULimit** *(optional=yes, default=unlimited)*
        Limits the amount of CPU time a process can use before being stopped (in minutes).

Example
--------

.. code:: xml

  <restrictions JobMemoryLimit="3G" ProcessMemoryLimit="2G" ElapsedTimeLimit="360" />

`Back to Root <#anchor-root>`_

.. _wolf_config-command-element:

``command`` Element
===================

*optional=no, default=N/A,* `parent element: archive <#the-archive-element>`_

The command executed is created with the command element. This section of the configuration describes:

* the resources needed to execute: binary, prerequisites,
* the arguments passed to the command line, and
* the output expected upon completion of the task.

Attributes
-----------

* **keyword** *(optional=no, default=N/A)*
        Uniquely identifies this task in the archive
* **timeout** *(optional=yes, default=N/A)*
        Terminate the command if the timeout is reached (in minutes).
* **winver** *(optional=yes, default=always execute)*
        Limits the execution of this command to one or several specific versions of Windows.
        The valid values of this attribute are:

        * winver="X.x": this command will only execute on Windows major version X and minor x, 
        * winver="X.x+": this command will only execute on Windows version "X.x" and successors, 
        * winver="X.x-": this command will only execute on Windows version "X.x" and predecessors.
* **queue** *(optional=yes, default=queue)*
        Configures the behavior of the archive engine for the output of this command.
        The available values for this attribute are as follows.

        * flush: the command produces a lot of output the engine must archive immediately,
        * Any other value will configure the output of this command to be queued until the next flush or the end of all the commands.
* **systemtype** *(optional=yes, default=always execute)*
        Configures if a specific command should be run depending on the system type.
        The available values for this attribute are:

        * WorkStation: for client workstations
        * Server: for general purpose servers
        * DomainController: for domain controllers

        Values can be combined with '|'. For example, Server|DomainController results in executing the command on all servers.
* **diskfree** *(optional=yes, default=none)*
        Stop command execution if disk free space requirement is not satisfied anymore (ex: "10GB")
* **optional** *(optional=yes, default=false (command not optional))*
        Marks a command execution as optional (i.e. not executed by default)

Example
--------

.. code:: xml

  <command keyword='NTFSInfo'  queue='flush'>
            <execute name='DFIR-Orc.exe' run='self:#NTFSInfo' />
            <argument>/config=res:#ntfsinfo_basic</argument>
            <output name='NTFSInfo'
                    source='Directory' filematch='\*.csv'
                    argument='/fileinfo={DirectoryName}' />
            <output name='NTFSInfo.log' source='StdOut' />
  </command>

`Back to Root <#anchor-root>`_

.. _wolf_config-execute-element:

``execute`` Element
===================

*optional=no, default=N/A,* `parent element: command <#command-element>`_

Configures the program to be executed.
It can be a local command from the file system or an embedded resource.
On 64-bit platforms, the run64 attribute is evaluated first and used if available.
If not, ``DFIR-Orc.exe WolfLauncher`` evaluates the run attribute.

Similarly, on 32-bit platforms, the run32 attribute is evaluated first and used if available.
If not, ``DFIR-Orc.exe WolfLauncher`` evaluates the run attribute.
Attributes named run, run32 and run64 can use the :doc:`resource syntax <resources>` or directly reference a file on the live system (environment variables are expanded).

Attributes
-----------

* **name** *(optional=no, default=N/A)*
        Provides the name of a temporary file to be extracted (if need be)
* **run** *(optional=yes, default=N/A)*
        Provides the reference to the binary to execute (either on the file system or as a resource)
* **run32** *(optional=yes, default=N/A)*
        Provides the reference to the binary to execute on 32-bit platforms
* **run64** *(optional=yes, default=N/A)*
        Provides the reference to the binary to execute on 64-bit platforms

Example
--------

.. code:: xml

  <execute name='ipconfig.exe' run='%windir%\System32\ipconfig.exe' />

`Back to Root <#anchor-root>`_

``input`` Element
=================

*optional=yes, default=N/A,* `parent element: command <#command-element>`_

Configures the files on which the execution depends (typically a configuration file or input file).
Command-line arguments can be passed to a tool using the argument attribute.

Since 10.2.8, a file given as ``source`` does not need to exist when the configuration is read (the command was discarded before).

Attributes
-----------

* **name** *(optional=no, default=N/A)*
      Name of the extracted file
* **source** *(optional=no, default=N/A)*
      Describes the source for this input. Typically this is a resource of the ``DFIR-Orc.exe`` PE file.
* **argument** *(optional=yes, default=empty)*
      A command line argument to specify this input file to the executed command. Order is preserved.

Example
--------

.. code:: xml

  <input  name='NTFSInfo_Config.xml' source='res:#NTFSINFO_Config'
    argument='/config={FileName}' />

`Back to Root <#anchor-root>`_

``output`` Element
==================

*optional=yes, default=N/A,* `parent element: command <#command-element>`_

Configures the outputs of the command execution.
Command-line arguments to further specify the output can be passed to a tool using the argument attribute.

Attributes
-----------

* **name** *(optional=no, default=N/A)*
        This is the file name (relative to the temp dir) of the expected output of the execution
* **source** *(optional=no, default=N/A)*
        This is the type of output:

        - "StdOut" is the console output
        - "StdErr" is the error console output
        - "StdOutErr" represents the normal and error console outputs combined
        - "File" is a single output file
        - "Directory" is a list of files from a directory
* **argument** *(optional=yes, default=N/A)*
      A command-line argument to specify this output to the executed command. Order is preserved.
* **filematch** *(optional=yes, default=N/A)*
      Filters the content of the directory to a subset of expected files matching a DOS pattern (for instance \*.csv).

Examples
--------

.. code:: xml

  <output name='NTFSInfo_AllRecords'     
            source='Directory' filematch='\*.csv' 
            argument='/fileinfo={DirectoryName}' />


.. code:: xml

  <output  name='USNInfo.log' source='StdOut' />

`Back to Root <#anchor-root>`_

.. _Anchor-argument:

``argument`` Element
====================

*optional=yes, default=N/A,* `parent element: command <#command-element>`_

This element will add an argument to the command line of the executed command.

Attributes
-----------

None

Example
--------

.. code:: xml

  <argument>/config=MyConfig.xml /verbose</argument>

`Back to Root <#anchor-root>`_

