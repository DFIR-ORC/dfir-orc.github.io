==========================
DFIR-ORC Execution Outcome
==========================

The DFIR-ORC Execution Outcome (introduced in dfir-orc v10.1.0) is a json file to summarize the dfir-orc execution results.
It is written at the end of the collection when an ``outcome`` element is configured (see :doc:`wolf_config`).

.. note:: When a ``recipient`` is configured in the :doc:`WolfLauncher configuration <wolf_config>`, this file is encrypted since 10.4.0: it is written as ``<name>.7z.p7b`` and must be decrypted (for instance with orc-decrypt) before it is read. ``encrypt="no"`` on the element keeps it in clear text (see :ref:`wolf_config-run-artifacts`).

Content
-------

As of 10.4, the ``outcome`` element holds:

* id: The identifier of this run (the same as in the :doc:`outline <outline>`)
* timestamp, start, end: The timestamp string of the run, its start and end time
* computer_name, system_type: The DFIR-ORC computer name and the system type
* time_zone: The time zone of the host (added in 10.3.0): ``daylight``, ``daylight_bias``, ``standard``, ``standard_bias``, ``current_bias``, ``current`` (``daylight`` or ``standard``) and ``time_zone_key_name`` (the registry key name of the time zone, always in English)
* capsule: The SHA1 and command line of the capsule (it replaces the former ``mothership`` entry, see :ref:`architecture-capsule`)
* wolf_launcher: The SHA1, ``version``, ``commit`` (10.4.1) and command line of WolfLauncher
* console, log: The names of the console output and log files
* command_set: For each archive, its start and end, job statistics, the archive (name, SHA1, size, files) and its commands (command line, start, end, exit code, pid, SHA1, times, IO counters and output files)

When a recipient is configured, the outcome is written compressed and encrypted like an archive, with a ``.7z.p7b`` suffix (e.g. ``outcome.json.7z.p7b``), unless its element sets ``encrypt="no"``. It is decrypted with ``orc-decrypt`` and the private key of any recipient, as described in :ref:`Decrypting a collection <wolf_config-decrypting-files>`.

Example
-------

.. code:: json

    {
        "version": "1.0",
        "dfir-orc": {
            "outcome": {
                "timestamp": "2021-02-01T14:42:34Z",
                "computer_name": "PC",
                "time_zone": {
                    "daylight": "Romance Daylight Time",
                    "daylight_bias": -60,
                    "standard": "Romance Standard Time",
                    "standard_bias": 0,
                    "current_bias": -60,
                    "current": "standard",
                    "time_zone_key_name": "Romance Standard Time"
                },
                "capsule": {
                    "sha1": "...",
                    "command_line": "\"c:\\orc.exe\" /key=GetEvt_Little /overwrite"
                },
                "wolf_launcher": {
                    "sha1": "...",
                    "version": "10.4.1",
                    "commit": "...",
                    "command_line": "\"C:\\Users\\foo\\AppData\\Local\\Temp\\14_DFIR-Orc_x64.exe\" WolfLauncher /key=GetEvt_Little /overwrite"
                },
                "command_set": [
                    {
                        "name": "ORC_Custom",
                        "start": "2021-02-01T14:42:34Z",
                        "end": "2021-02-01T14:43:33Z",
                        "statistics": {
                            "io_counters": {
                                "read_operation": 91546,
                                "read_transfer": 2974589180,
                                "write_operation": 32,
                                "write_transfer": 8162543,
                                "other_operation": 1078,
                                "other_transfer": 756578
                            },
                            "process": 2,
                            "process_memory_peak": 3296743424,
                            "job_memory_peak": 0,
                            "active_proces": 0,
                            "terminated_process": 0,
                            "page_fault": 1194396
                        },
                        "archive": {
                            "name": "ORC_WorkStation_PC_ORC_Custom.7z",
                            "size": 8079202,
                            "files": [
                                {
                                    "name": "Config.xml",
                                    "size": 35904
                                },
                                {
                                    "name": "Event.7z",
                                    "size": 8066849
                                },
                                {
                                    "name": "Event.dev.log",
                                    "size": 53834
                                },
                                {
                                    "name": "Event.log",
                                    "size": 41672
                                }
                            ]
                        },
                        "commands": [
                            {
                                "name": "GetEVT_little",
                                "command_line": "\"C:\\Users\\user\\AppData\\...",
                                "start": "2021-02-01T14:42:34Z",
                                "end": "2021-02-01T14:43:32Z",
                                "exit_code": 0,
                                "pid": 13560,
                                "user_time": 48,
                                "kernel_time": 48,
                                "io_counters": {
                                    "read_operation": 91546,
                                    "read_transfer": 2974589180,
                                    "write_operation": 32,
                                    "write_transfer": 8162543,
                                    "other_operation": 1028,
                                    "other_transfer": 754256
                                }
                            }
                        ]
                    }
                ]
            }
        }
    }
