

.. _data:


Data export
===========

The data api endpoint provides you with raw data from your networks using the JSON format. This is the same data you can export in CSV format using the VidiCenter website.


URL
---

``https://vidicenter.quividi.com/api/v1/data/``

Mandatory arguments
-------------------

* ``data_type``: The type of data you want to extract. Allowed values:

    * :ref:`compass <compass_export>`: Compass.
    * :ref:`extrapolated_ots <extrapolated_ots_export>`: Extrapolated OTS.
    * :ref:`extrapolated_watchers <extrapolated_watchers_export>`: Extrapolated Watchers.
    * :ref:`footfall <finest_footfall_export>`: Footfall.
    * :ref:`gate <aggregated_gate_export>`: Gate data.
    * :ref:`im <impression_multiplier_iab_export>`: Impression multiplier (IAB formula, with daytime backup values).
    * :ref:`im_nobackup <impression_multiplier_iab_nobackup_export>`: Impression multiplier (IAB formumla, without backup values).
    * :ref:`im_ots <impression_multiplier_ots_export>`: Impression multiplier (OTS formula, with daytime backup values).
    * :ref:`im_ots_nobackup <impression_multiplier_ots_nobackup_export>`: Impression multiplier (OTS formumla, without backup values).
    * :ref:`targeted_im <targeted_im_export>`: Targeted impression multiplier, broken down by gender and age bracket.
    * :ref:`ots <aggregated_ots_export>`: OTS data.
    * :ref:`pmp_sales_by_demographics <product_sales_by_demographics_export>`: Product sales by demographics.
    * :ref:`pmp_sales_funnel <product_sales_funnel_export>`: Sales funnel.
    * :ref:`proof_of_play_by_location_footfall_faces <proof_of_play_by_location_footfall_faces_export>`: Proof of play data (Footfall + Faces) grouped by location. This requires APC data.
    * :ref:`proof_of_play_by_location <proof_of_play_by_location_export>`: Proof of play data (Watchers) grouped by location. This requires APC data.
    * :ref:`proof_of_play_by_site_footfall_faces <proof_of_play_by_site_footfall_faces_export>`: Proof of play data (Footfall + Faces) grouped by site.  This requires APC data.
    * :ref:`proof_of_play_by_site <proof_of_play_by_site_export>`: Proof of play data (Watchers) grouped by site.  This requires APC data.
    * :ref:`proof_of_play_vehicle_person_by_location <proof_of_play_vehicle_person_by_location_export>`: Proof of play data (Vehicles + Footfall) grouped by location. This requires APC data.
    * :ref:`proof_of_play_vehicle_person_by_site <proof_of_play_vehicle_person_by_site_export>`: Proof of play data (Vehicles + Footfall) grouped by site.  This requires APC data.
    * :ref:`vehicles_footfall <finest_vehicles_footfall_export>`: Vehicles + Footfall.
    * :ref:`vehicles <finest_vehicles_export>`: Vehicles.
    * :ref:`viewers_apc <finest_viewers_apc_export>`: Viewers with content data. Will only contain viewers who have content data.
    * :ref:`viewers <finest_viewers_export>`: Viewers data.
    * :ref:`content_plays <content_plays_export>`: Content plays.
    * :ref:`retail_analytics_footfall <retail_analytics_footfall>`: Retail analytics zones footfall.
    * :ref:`retail_analytics_footfall_aggregated <retail_analytics_footfall_aggregated>`: Retail analytics zones footfall, aggregated per zone and time bucket.

* ``time_resolution``: The time resolution used in the aggregation. Allowed values:

    * ``finest``: Do not aggregate, display all raw objects (unavailable for OTS, Gate, Proof of play, Footfall, Vehicle and Retail analytics aggregated exports).
    * ``5m``: 5 minutes aggregates.
    * ``10m``: 10 minutes aggregates.
    * ``15m``: 15 minutes aggregates.
    * ``30m``: 30 minutes aggregates.
    * ``1h``: 1 hour aggregates.
    * ``1d``: 1 day aggregates.
    * ``7d``: 7 days aggregates.
    * ``30d``: 30 days aggregates.
    * ``1M``: 1 month aggregates.

Note that the Viewers with content data export only support ``finest`` exports.

* ``start``: The start time for the export. Expected format is ``YYYY-MM-DDTHH:mm:SS``. For example, 2016 August 25 at 8:05PM would be ``2016-08-25T20:05:00``.
* ``end``: The end time for the export. Expected format is ``YYYY-MM-DDTHH:mm:SS``.

Sources
-------

The api endpoint expects you to specify at least one of the following values:

* ``locations``: A comma separated list of location ids.
* ``sites``: A comma separated list of site ids.
* ``location_tags``: A comma separated list of location tag ids.
* ``site_tags``: A comma separated list of site tag ids.

Optional arguments
------------------

* ``group_by_demographics``: If specified, will group the aggregate by demographics for each gender and each age group. Only works with aggregated viewers export.
* ``force_rebuild``: Force the reconstruction of the export. See `Asynchronous usage`_. Note that this parameter is active as soon as it is given in the query. Hence both ``force_rebuild=1`` and ``force_rebuild=true`` would force a rebuild, but ``force_rebuild=false`` also does.
* ``content_ids``: If specified, will filter the results to show only the relevant content id's. Optional argument, only works with viewers, viewers_apc, extrapolated_watchers and the proof of play exports. The viewers and extrapolated_watchers exports then only count the viewers who paid attention to one of these contents. Specify one or more content id's separated by a comma.
* ``average_content_duration``: Only relevant for IM IAB and Targeted IM exports.
* ``status_only``: Only report on the export status, do not retrieve the data. Note that this parameter is active as soon as it is given in the query. Hence both ``status_only=1`` and ``status_only=true`` would activate this option, but ``status_only=false`` also does.

Response's form
---------------

This api endpoint returns a JSON dictionary. It will always contain the ``state`` key:

* ``started``: your export just started.
* ``in_progress``: we are processing your export and the data is not ready just yet.
* ``finished``: the export is done, your data is available.
* ``failed``: an error occurred with your export.

The dictionary may also contain the following keys:

* ``fail_reason``: in case of failure, may help you understand what happened.
* ``creation_date``: the creation date of your export.
* ``data``: the actual export data.

Asynchronous usage
------------------

The export data endpoint is asynchronous. The first time you make a specific request, VidiCenter will start working on your export. When you make the same request again, the response will let you know if the export is done or not in the ``status`` field.

Export are cached for around 24 hours. If you want to ignore the cache and force VidiCenter to build a new export, you can use the ``force_rebuild`` parameter.

Rate limiting
-------------

Exports can be intensive on our servers so we limit the number of exports one user can start in parallel. **You cannot start more than 3 exports in parallel**.

Ordering
--------

At this time it is not possible to ask for a specific ordering of the data. The data will be served as is, with no pre-defined ordering.

curl examples
-------------

Here are some examples on how to make calls against the data export API.

First call starts the export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1056&data_type=viewers&start=2016-04-29T10:00:00&end=2016-04-29T11:00:00&time_resolution=1h'
    {
        "state": "started"
    }

We immediately make the same call
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1056&data_type=viewers&start=2016-04-29T10:00:00&end=2016-04-29T11:00:00&time_resolution=1h'
    {
        "state": "in_progress",
        "creation_date": "2016-08-25 15:22:35"
    }

Some time later, the same call returns the data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1056&data_type=viewers&start=2016-04-29T10:00:00&end=2016-04-29T11:00:00&time_resolution=1h'
    {
        "state": "finished",
        "data": [...],
        "creation_date": "2016-08-25 15:22:35"
    }

We may ask for VidiCenter to rebuild the exports, to take into accounts recent uploads for example
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1056&data_type=viewers&start=2016-04-29T10:00:00&end=2016-04-29T11:00:00&time_resolution=1h&force_rebuild=1'
    {
        "state": "started"
    }


Data formats
------------

.. _data note:

Note
^^^^

Data api endpoints which contain a ``period_start`` (*YYYY-MM-DD hh:mm*) key, are also filled with additional keys derivated from the latter:

* ``period_start_date``: date of the current event (*YYYY-MM-DD*)
* ``period_start_time``: time of the current event (*hh:mm*)


.. _finest_viewers_export:

Finest viewers export
^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""

* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current viewer event - see :ref:`data note`.

And the following metrics, which apply to the current viewer event:

* ``gender``: numeric identifier for gender. Possible values:

    * ``0``: unknown
    * ``1``: male
    * ``2``: female

* ``age``: numeric identifier for age group. Possible values:

    * ``0``: unknown
    * ``1``: child
    * ``2``: young adult
    * ``3``: adult
    * ``4``: senior

* ``vr_id``: vidireports id.
* ``footfall_id``: vidireports id of the corresponding footfall record.
* ``footfall_start``: timestamp of the corresponding footfall record.
* ``age_value``: numeric age in years (core only), ``null`` without an age estimate.
* ``dwell_time_in_tenths_of_sec``: dwell time in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: attention time in **tenths of seconds**.
* Mood values (core only) are given in percentage, they represent the distribution of a viewer's mood over time. The sum of the five moods totals 100. Each mood is a key:

    * ``very_happy``
    * ``happy``
    * ``neutral``
    * ``unhappy``
    * ``very_unhappy``

PRO example
"""""""""""

Core keys are present, but are filled with ``null`` values.

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=8264&start=2018-01-29T00:00:00&end=2018-01-29T02:00:00&data_type=viewers&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "happy":null,
                "dwell_time_in_tenths_of_sec":41,
                "gender":1,
                "age":3,
                "age_value":null,
                "neutral":null,
                "unhappy":null,
                "very_unhappy":null,
                "attention_time_in_tenths_of_sec":16,
                "period_start":"2018-01-29T00:00:27",
                "location_id":8264,
                "very_happy":null
            },
            {
                "happy":null,
                "dwell_time_in_tenths_of_sec":54,
                "gender":1,
                "age":2,
                "age_value":null,
                "neutral":null,
                "unhappy":null,
                "very_unhappy":null,
                "attention_time_in_tenths_of_sec":39,
                "period_start":"2018-01-29T00:03:57",
                "location_id":8264,
                "very_happy":null
            }
        ],
        "creation_date":"2018-01-29 09:24:18"
    }

Core example
""""""""""""

Core values are present.

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=8866&start=2018-01-29T00:00:00&end=2018-01-29T02:00:00&data_type=viewers&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "happy":0.0,
                "dwell_time_in_tenths_of_sec":24,
                "gender":2,
                "age":2,
                "age_value":19,
                "neutral":66.66666666666666,
                "unhappy":0.0,
                "very_unhappy":0.0,
                "attention_time_in_tenths_of_sec":8,
                "period_start":"2018-01-29T01:28:52",
                "location_id":8866,
                "very_happy":33.333333333333336
            },
            {
                "happy":49.80392156862745,
                "dwell_time_in_tenths_of_sec":37,
                "gender":1,
                "age":3,
                "age_value":57,
                "neutral":0.39215686274509665,
                "unhappy":49.80392156862745,
                "very_unhappy":0.0,
                "attention_time_in_tenths_of_sec":3,
                "period_start":"2018-01-29T00:25:18",
                "location_id":8866,
                "very_happy":0.0
            }
        ],
        "creation_date":"2018-01-29 09:18:53"
    }



.. _finest_viewers_apc_export:

Finest viewers APC export
^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""

Viewers APC exports contain the same keys than `Finest viewers export`_ (the exception being ``start_time`` replacing ``period_start``), and a few more:

* ``contents``: contains the list of contents played while the viewer was in front of the camera. Each content has the following keys:

    * ``content_id``: identifier of the content played.
    * ``campaign_id``: always ``null``; kept for backwards compatibility.

    And the following metrics, which apply to the current viewer event for this content:

    * ``dwell_time_in_milliseconds``: cumulated dwell time, in **milliseconds**.
    * ``attention_time_in_milliseconds``: cumulated attention time, in **milliseconds**.
    * Mood time values (core only), in **milliseconds**:
        * ``very_happy_time``
        * ``happy_time``
        * ``neutral_time``
        * ``unhappy_time``
        * ``very_unhappy_time``

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=38918&start=2018-01-14T00:00:00&end=2018-01-14T10:00:00&data_type=viewers_apc&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "dwell_time_in_tenths_of_sec":29,
                "start_time":"2018-01-14T09:29:10",
                "gender":2,
                "age":1,
                "age_value":8,
                "neutral":70.2,
                "unhappy":0.0,
                "attention_time_in_tenths_of_sec":12,
                "location_id":38918,
                "very_unhappy":0.0,
                "very_happy":9.8,
                "contents":[
                    {
                        "campaign_id":null,
                        "dwell_time_in_milliseconds":928,
                        "unhappy_time":0,
                        "happy_time":0,
                        "very_happy_time":0,
                        "very_unhappy_time":0,
                        "attention_time_in_milliseconds":192,
                        "content_id":"my_very_own_content_id",
                        "neutral_time":192
                    },
                    {
                        "campaign_id":null,
                        "dwell_time_in_milliseconds":925,
                        "unhappy_time":0,
                        "happy_time":0,
                        "very_happy_time":0,
                        "very_unhappy_time":0,
                        "attention_time_in_milliseconds":925,
                        "content_id":"another_content_id",
                        "neutral_time":925
                    }
                ],
                "happy":20.0
            },
            {
                "dwell_time_in_tenths_of_sec":10,
                "start_time":"2018-01-14T09:21:54",
                "gender":2,
                "age":3,
                "age_value":40,
                "neutral":33.33,
                "unhappy":0.0,
                "attention_time_in_tenths_of_sec":5,
                "location_id":38918,
                "very_unhappy":0.0,
                "very_happy":0.0,
                "contents":[
                    {
                        "campaign_id":null,
                        "dwell_time_in_milliseconds":15,
                        "unhappy_time":0,
                        "happy_time":542,
                        "very_happy_time":0,
                        "very_unhappy_time":0,
                        "attention_time_in_milliseconds":542,
                        "content_id":"my_very_own_content_id",
                        "neutral_time":0
                    }
                ],
                "happy":66.67
            }
        ],
        "creation_date":"2018-01-29 09:56:11"
    }


.. _aggregated_viewers_export:

Aggregated viewers export
^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``watcher_count``: number of watchers.
* ``dwell_time_in_tenths_of_sec``: cumulated dwell time, in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: cumulated attention time, in **tenths of seconds**.
* ``conversion_ratio``: number of watcher divided by the number of OTS. Not present if grouping by demographics.
* ``gender``: numeric identifier for gender, if grouping by demographics. Possible values:

    * ``0``: unknown
    * ``1``: male
    * ``2``: female

* ``age``: numeric identifier for age, if grouping by demographics. Possible values:

    * ``0``: unknown
    * ``1``: child
    * ``2``: young adult
    * ``3``: adult
    * ``4``: senior

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=viewers&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "dwell_time_in_tenths_of_sec":12,
                "conversion_ratio":11.11111111111111,
                "watcher_count":1,
                "attention_time_in_tenths_of_sec":3,
                "period_start":"2018-01-29 02:00:00",
                "location_id":4636
            },
            {
                "dwell_time_in_tenths_of_sec":0,
                "conversion_ratio":0.0,
                "watcher_count":0,
                "attention_time_in_tenths_of_sec":0,
                "period_start":"2018-01-29 03:00:00",
                "location_id":4636
            },
            {
                "dwell_time_in_tenths_of_sec":83,
                "conversion_ratio":27.272727272727273,
                "watcher_count":3,
                "attention_time_in_tenths_of_sec":27,
                "period_start":"2018-01-29 04:00:00",
                "location_id":4636
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }


Group by demographics example
"""""""""""""""""""""""""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=9876&start=2018-01-29T04:00:00&end=2018-01-29T04:59:59&data_type=viewers&time_resolution=1h&group_by_demographics=1'
    {
        "state":"finished",
        "data":[
            {
                "dwell_time_in_tenths_of_sec":83,
                "gender":1,
                "age":3,
                "watcher_count":3,
                "attention_time_in_tenths_of_sec":27,
                "period_start":"2018-01-29 04:00:00",
                "location_id":9876
            },
            {
                "dwell_time_in_tenths_of_sec":null,
                "gender":0,
                "age":0,
                "watcher_count":0,
                "attention_time_in_tenths_of_sec":null,
                "period_start":"2018-01-29 04:00:00",
                "location_id":9876
            },
            ...
        ],
        "creation_date":"2018-01-29 10:12:28"
    }


.. _aggregated_ots_export:

Aggregated OTS export
^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``ots_count``: cumulated number of OTS.
* ``effective_ots_count``: cumulated number of effective OTS (OTS falling within the effective viewing angle). Returned for the ``1h``, ``1d``, ``7d`` and ``1M`` time resolutions.
* ``duration``: cumulated duration of the OTS events, in seconds.
* ``watcher_count``: cumulated number of watchers.
* ``status``: operational status of the data source during the segment. Only populated for the ``15m`` time resolution.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1467&start=2018-01-29T00:00:00&end=2018-01-29T04:59:59&data_type=ots&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "duration":3600,
                "watcher_count":3,
                "period_start":"2018-01-29 00:00:00",
                "location_id":1467,
                "ots_count":4,
                "effective_ots_count":3
            },
            {
                "duration":3600,
                "watcher_count":0,
                "period_start":"2018-01-29 01:00:00",
                "location_id":1467,
                "ots_count":0,
                "effective_ots_count":0
            },
            {
                "duration":3600,
                "watcher_count":1,
                "period_start":"2018-01-29 02:00:00",
                "location_id":1467,
                "ots_count":9,
                "effective_ots_count":6
            },
            {
                "duration":3600,
                "watcher_count":0,
                "period_start":"2018-01-29 03:00:00",
                "location_id":1467,
                "ots_count":0,
                "effective_ots_count":0
            },
            {
                "duration":3600,
                "watcher_count":3,
                "period_start":"2018-01-29 04:00:00",
                "location_id":1467,
                "ots_count":11,
                "effective_ots_count":8
            }
        ],
        "creation_date":"2018-01-29 10:15:49"
    }


.. _aggregated_gate_export:

Aggregated gate export
^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``gate_id``: unique numeric identifier of the gate.
* ``in_count``: cumulated number of people who entered the gate.
* ``out_count``: cumulated number of people who exited the gate.
* ``duration``: cumulated duration of the gate events, in seconds.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=26549&start=2018-01-19T10:00:00&end=2018-01-19T12:59:59&data_type=gate&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "in_count":8,
                "gate_id":1,
                "out_count":18,
                "duration":3600,
                "period_start":"2018-01-19 10:00:00",
                "location_id":26549
            },
            {
                "in_count":14,
                "gate_id":1,
                "out_count":36,
                "duration":3600,
                "period_start":"2018-01-19 11:00:00",
                "location_id":26549
            },
            {
                "in_count":16,
                "gate_id":1,
                "out_count":32,
                "duration":3600,
                "period_start":"2018-01-19 12:00:00",
                "location_id":26549
            }
        ],
        "creation_date":"2018-01-29 10:23:23"
    }


.. _proof_of_play_by_location_export:

Proof of play by location export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``content_id``: identifier of the content played.

And the following metrics, which apply to the current aggregate:

* ``content_duration``: cumulated play duration of the content, in seconds.
* ``duration``: total observation time, in seconds.
* ``impressions``: estimated amount of impressions calculated using the conversion ratio.
* ``play_count``: how many times the content was played.
* ``impressions_per_play``: number of impressions divided by number of plays.
* ``watchers``: number of watchers.
* ``watchers_2sec``: number of watchers with an attention time > 2 seconds.
* ``dwell_time_in_tenths_of_sec``: cumulated dwell time, in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: cumulated attention time, in **tenths of seconds**.
* ``avg_dwell_time_in_tenths_of_sec``: average dwell time per watcher, in **tenths of seconds**.
* ``avg_attention_time_in_tenths_of_sec``: average attention time per watcher, in **tenths of seconds**.

When the ``group_by_demographics=1`` optional argument is used, the watcher count is additionally broken down into the following keys (as shown in the example below): ``watchers_masked``, ``watchers_child_male``, ``watchers_young_adult_male``, ``watchers_adult_male``, ``watchers_senior_male``, ``watchers_child_female``, ``watchers_young_adult_female``, ``watchers_adult_female``, ``watchers_senior_female``.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=proof_of_play_by_location&time_resolution=1h&group_by_demographics=1'
    {
        "state":"finished",
        "data":[
            {
                "content_duration":60,
                "content_id":"content one",
                "duration":3600,
                "impressions":32,
                "location_id":4636,
                "period_start":"2018-01-29 02:00:00",
                "play_count":12,
                "impressions_per_play":2.67,
                "watchers":8,
                "watchers_masked":2,
                "watchers_child_male":0,
                "watchers_young_adult_male":1,
                "watchers_adult_male":1,
                "watchers_senior_male":0,
                "watchers_child_female":1,
                "watchers_young_adult_female":1,
                "watchers_adult_female":2,
                "watchers_senior_female":0,
                "watchers_2sec":6,
                "dwell_time_in_tenths_of_sec": 540,
                "attention_time_in_tenths_of_sec": 120,
                "avg_dwell_time_in_tenths_of_sec": 68,
                "avg_attention_time_in_tenths_of_sec": 15
            },
            {
                "content_duration":110,
                "content_id":"content one",
                "duration":3600,
                "impressions":96,
                "location_id":4636,
                "period_start":"2018-01-29 03:00:00",
                "play_count":22,
                "impressions_per_play":4.36,
                "watchers":64,
                "watchers_masked":60,
                "watchers_child_male":0,
                "watchers_young_adult_male":1,
                "watchers_adult_male":1,
                "watchers_senior_male":0,
                "watchers_child_female":1,
                "watchers_young_adult_female":1,
                "watchers_adult_female":0,
                "watchers_senior_female":0,
                "watchers_2sec":20,
                "dwell_time_in_tenths_of_sec": 1050,
                "attention_time_in_tenths_of_sec": 380,
                "avg_dwell_time_in_tenths_of_sec": 16,
                "avg_attention_time_in_tenths_of_sec": 6
            },
            {
                "content_duration":165,
                "content_id":"content one",
                "duration":3600,
                "impressions":8,
                "location_id":4636,
                "period_start":"2018-01-29 04:00:00",
                "play_count":33,
                "impressions_per_play":0.24,
                "watchers":4,
                "watchers_masked":2,
                "watchers_child_male":0,
                "watchers_young_adult_male":1,
                "watchers_adult_male":1,
                "watchers_senior_male":0,
                "watchers_child_female":0,
                "watchers_young_adult_female":0,
                "watchers_adult_female":0,
                "watchers_senior_female":0,
                "watchers_2sec":1,
                "dwell_time_in_tenths_of_sec": 60,
                "attention_time_in_tenths_of_sec": 30,
                "avg_dwell_time_in_tenths_of_sec": 15,
                "avg_attention_time_in_tenths_of_sec": 8
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }


.. _proof_of_play_by_site_export:

Proof of play by site export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``site_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``content_id``: identifier of the content played.

And the following metrics, which apply to the current aggregate:

* ``content_duration``: cumulated play duration of the content, in seconds.
* ``duration``: total observation time, in seconds.
* ``impressions``: estimated amount of impressions calculated using the conversion ratio.
* ``play_count``: how many times the content was played.
* ``impressions_per_play``: number of impressions divided by number of plays.
* ``watchers``: number of watchers.
* ``watchers_2sec``: number of watchers with an attention time > 2 seconds.
* ``dwell_time_in_tenths_of_sec``: cumulated dwell time, in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: cumulated attention time, in **tenths of seconds**.
* ``avg_dwell_time_in_tenths_of_sec``: average dwell time per watcher, in **tenths of seconds**.
* ``avg_attention_time_in_tenths_of_sec``: average attention time per watcher, in **tenths of seconds**.

When the ``group_by_demographics=1`` optional argument is used, the watcher count is additionally broken down into the following keys (as shown in the example below): ``watchers_masked``, ``watchers_child_male``, ``watchers_young_adult_male``, ``watchers_adult_male``, ``watchers_senior_male``, ``watchers_child_female``, ``watchers_young_adult_female``, ``watchers_adult_female``, ``watchers_senior_female``.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?sites=178&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=proof_of_play_by_site&time_resolution=1h&group_by_demographics=1'
    {
        "state":"finished",
        "data":[
            {
                "content_duration":50,
                "content_id":"content one",
                "duration":3600,
                "impressions":31,
                "period_start":"2018-01-29 02:00:00",
                "play_count":10,
                "impressions_per_play":3.10,
                "site_id":178,
                "watchers":7,
                "watchers_masked":1,
                "watchers_child_male":0,
                "watchers_young_adult_male":1,
                "watchers_adult_male":1,
                "watchers_senior_male":0,
                "watchers_child_female":1,
                "watchers_young_adult_female":1,
                "watchers_adult_female":2,
                "watchers_senior_female":0,
                "watchers_2sec":5,
                "dwell_time_in_tenths_of_sec": 90,
                "attention_time_in_tenths_of_sec": 50,
                "avg_dwell_time_in_tenths_of_sec": 13,
                "avg_attention_time_in_tenths_of_sec": 7
            },
            {
                "content_duration":110,
                "content_id":"content one",
                "duration":3600,
                "impressions":28,
                "period_start":"2018-01-29 03:00:00",
                "play_count":22,
                "impressions_per_play":1.27,
                "site_id":178,
                "watchers":14,
                "watchers_masked":12,
                "watchers_child_male":0,
                "watchers_young_adult_male":1,
                "watchers_adult_male":1,
                "watchers_senior_male":0,
                "watchers_child_female":0,
                "watchers_young_adult_female":0,
                "watchers_adult_female":0,
                "watchers_senior_female":0,
                "watchers_2sec":14,
                "dwell_time_in_tenths_of_sec": 360,
                "attention_time_in_tenths_of_sec": 190,
                "avg_dwell_time_in_tenths_of_sec": 26,
                "avg_attention_time_in_tenths_of_sec": 14
            },
            {
                "content_duration":20,
                "content_id":"content one",
                "duration":3600,
                "impressions":87,
                "period_start":"2018-01-29 04:00:00",
                "play_count":4,
                "impressions_per_play":21.75,
                "site_id":178,
                "watchers":42,
                "watchers_masked":22,
                "watchers_child_male":0,
                "watchers_young_adult_male":2,
                "watchers_adult_male":4,
                "watchers_senior_male":0,
                "watchers_child_female":8,
                "watchers_young_adult_female":4,
                "watchers_adult_female":2,
                "watchers_senior_female":0,
                "watchers_2sec":12,
                "dwell_time_in_tenths_of_sec": 950,
                "attention_time_in_tenths_of_sec": 420,
                "avg_dwell_time_in_tenths_of_sec": 23,
                "avg_attention_time_in_tenths_of_sec": 10
            }
        ],
        "creation_date":"2018-01-29 10:08:12"
    }


.. _proof_of_play_by_location_footfall_faces_export:

Proof of play by location (footfall + faces) export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This export is fully identical to the legacy proof of play by location export, except this one field:

* ``impressions``: amount of impressions based on footfall and vehicle tracker


.. _proof_of_play_by_site_footfall_faces_export:

Proof of play by site (footfall + faces) export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This export is fully identical to the legacy proof of play by site export, except this one field:

* ``impressions``: amount of impressions based on footfall and vehicle tracker


.. _proof_of_play_vehicle_person_by_location_export:

Proof of play by location export for Vehicles & Footfall data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``content_id``: identifier of the content played.

And the following metrics, which apply to the current aggregate:

* ``content_duration``: cumulated play duration of the content, in seconds.
* ``duration``: total observation time, in seconds.
* ``play_count``: how many times the content was played.
* ``vehicle_count``: number of vehicles.
* ``vehicle_impressions``: number of vehicles impressions.
* ``vehicle_presence_time``: cumulated presence time for vehicles, in **tenths of seconds**.
* ``avg_vehicle_presence_time``: average presence time for vehicles, in **tenths of seconds**.
* ``footfall_impressions``: number of footfall impressions.
* ``footfall_presence_time``: cumulated presence time for footfall, in **tenths of seconds**.
* ``avg_footfall_presence_time``: average presence time for footfall, in **tenths of seconds**.
* ``total_impressions``: sum of footfall and vehicle impressions.
* ``total_impressions_per_play``: number of impressions divided by number of plays.
* ``total_presence_time``: total presence time : impressions per vehicle * vehicle_presence_time + footfall_presence_time
* ``avg_presence_time``: average presence time for footfall and vehicles

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=123,124&start=2022-01-01T12:00:00&end=2022-01-01T12:59:59&data_type=proof_of_play_vehicle_person_by_location&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "vehicle_impressions": 153,
                "period_start": "2022-01-01 12:00:00",
                "location_id": "123",
                "content_id": "content one",
                "vehicle_count": 83,
                "vehicle_presence_time": 3290,
                "avg_vehicle_presence_time": 36,
                "footfall_impressions": 7.0,
                "footfall_presence_time": 254,
                "avg_footfall_presence_time": 36,
                "duration": 3600,
                "content_duration": 616.45,
                "play_count": 77,
                "total_impressions": 160.0,
                "total_impressions_per_play": 2.08,
                "total_presence_time": 6321,
                "avg_presence_time": 39
            },
            {
                "vehicle_impressions": 155,
                "period_start": "2022-01-01 12:00:00",
                "location_id": "124",
                "content_id": "content two",
                "vehicle_count": 84,
                "vehicle_presence_time": 3432,
                "avg_vehicle_presence_time": 35,
                "footfall_impressions": 6.0,
                "footfall_presence_time": 179,
                "avg_footfall_presence_time": 29,
                "duration": 3600,
                "content_duration": 623.67,
                "play_count": 78,
                "total_impressions": 161.0,
                "total_impressions_per_play": 2.06,
                "total_presence_time": 6514,
                "avg_presence_time": 40
            }
        ],
        "creation_date":"2022-05-29 10:00:00"
    }


.. _proof_of_play_vehicle_person_by_site_export:

Proof of play by site export for Vehicles & Footfall data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


Expected keys
"""""""""""""
* ``site_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``content_id``: identifier of the content played.

And the following metrics, which apply to the current aggregate:

* ``content_duration``: cumulated play duration of the content, in seconds.
* ``duration``: total observation time, in seconds.
* ``play_count``: how many times the content was played.
* ``vehicle_count``: number of vehicles.
* ``vehicle_impressions``: number of vehicles impressions.
* ``vehicle_presence_time``: cumulated presence time for vehicles, in **tenths of seconds**.
* ``avg_vehicle_presence_time``: average presence time for vehicles, in **tenths of seconds**.
* ``footfall_impressions``: number of footfall impressions.
* ``footfall_presence_time``: cumulated presence time for footfall, in **tenths of seconds**.
* ``avg_footfall_presence_time``: average presence time for footfall, in **tenths of seconds**.
* ``total_impressions``: sum of footfall and vehicle impressions.
* ``total_impressions_per_play``: number of impressions divided by number of plays.
* ``total_presence_time``: total presence time : impressions per vehicle * vehicle_presence_time + footfall_presence_time
* ``avg_presence_time``: average presence time for footfall and vehicles

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?sites=1234,1235&start=2022-01-01T12:00:00&end=2022-01-01T12:59:59&data_type=proof_of_play_vehicle_person_by_site&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "vehicle_impressions": 153,
                "period_start": "2022-01-01 12:00:00",
                "site_id": "1234",
                "content_id": "content one",
                "vehicle_count": 83,
                "vehicle_presence_time": 3290,
                "avg_vehicle_presence_time": 36,
                "footfall_impressions": 7.0,
                "footfall_presence_time": 254,
                "avg_footfall_presence_time": 36,
                "duration": 3600,
                "content_duration": 616.45,
                "play_count": 77,
                "total_impressions": 160.0,
                "total_impressions_per_play": 2.08,
                "total_presence_time": 6321,
                "avg_presence_time": 39
            },
            {
                "vehicle_impressions": 155,
                "period_start": "2022-01-01 12:00:00",
                "site_id": "1234",
                "content_id": "content two",
                "vehicle_count": 84,
                "vehicle_presence_time": 3432,
                "avg_vehicle_presence_time": 35,
                "footfall_impressions": 6.0,
                "footfall_presence_time": 179,
                "avg_footfall_presence_time": 29,
                "duration": 3600,
                "content_duration": 623.67,
                "play_count": 78,
                "total_impressions": 161.0,
                "total_impressions_per_play": 2.06,
                "total_presence_time": 6514,
                "avg_presence_time": 40
            }
        ],
        "creation_date":"2022-05-29 10:00:00"
    }


.. _extrapolated_watchers_export:

Extrapolated watchers export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``watcher_count``: number of watchers.
* ``dwell_time_in_tenths_of_sec``: cumulated dwell time, in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: cumulated attention time, in **tenths of seconds**.

Mandatory arguments
"""""""""""""""""""

* ``extrapolation_amount``: integer value that defines to how many locations we should extrapolate. Leave this empty to get the average of the sampled locations.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=extrapolated_watchers&time_resolution=1h&extrapolation_amount=12'
    {
        "state":"finished",
        "data":[
            {
                "dwell_time_in_tenths_of_sec":12,
                "watcher_count":1,
                "attention_time_in_tenths_of_sec":3,
                "period_start":"2018-01-29 02:00:00"
            },
            {
                "dwell_time_in_tenths_of_sec":0,
                "watcher_count":0,
                "attention_time_in_tenths_of_sec":0,
                "period_start":"2018-01-29 03:00:00"
            },
            {
                "dwell_time_in_tenths_of_sec":83,
                "watcher_count":3,
                "attention_time_in_tenths_of_sec":27,
                "period_start":"2018-01-29 04:00:00"
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }


.. _extrapolated_ots_export:

Extrapolated OTS export
^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``ots_count``: cumulated number of OTS.
* ``duration``: cumulated duration of the OTS events, in seconds.
* ``watcher_count``: cumulated number of watchers.

Mandatory arguments
"""""""""""""""""""

* ``extrapolation_amount``: integer value that defines to how many locations we should extrapolate. Leave this empty to get the average of the sampled locations.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1467&start=2018-01-29T00:00:00&end=2018-01-29T04:59:59&data_type=extrapolated_ots&time_resolution=1h&extrapolation_amount=12'
    {
        "state":"finished",
        "data":[
            {
                "duration":3600,
                "watcher_count":3,
                "period_start":"2018-01-29 00:00:00",
                "ots_count":4
            },
            {
                "duration":3600,
                "watcher_count":0,
                "period_start":"2018-01-29 01:00:00",
                "ots_count":0
            },
            {
                "duration":3600,
                "watcher_count":1,
                "period_start":"2018-01-29 02:00:00",
                "ots_count":9
            },
            {
                "duration":3600,
                "watcher_count":0,
                "period_start":"2018-01-29 03:00:00",
                "ots_count":0
            },
            {
                "duration":3600,
                "watcher_count":3,
                "period_start":"2018-01-29 04:00:00",
                "ots_count":11
            }
        ],
        "creation_date":"2018-01-29 10:15:49"
    }

.. _finest_footfall_export:

Finest footfall export
^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""

* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current footfall event - see :ref:`data note`.
* ``footfall_presence_time``: presence time of the current person, in **tenths of seconds**.
* ``vr_id``: vidireports id.
* ``watcher_id``: vidireports id of the corresponding watcher record.
* ``watcher_start``: timestamp of the corresponding watcher record.
* ``tracking_mode``: the tracking mode used to detect the person.

Example
"""""""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=8264&start=2018-01-29T00:00:00&end=2018-01-29T02:00:00&data_type=persons&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "footfall_presence_time":41,
                "period_start":"2018-01-29T00:00:27",
                "location_id":8264
            },
            {
                "footfall_presence_time":54,
                "period_start":"2018-01-29T00:03:57",
                "location_id":8264
            }
        ],
        "creation_date":"2018-01-29 09:24:18"
    }

.. _aggregated_footfall_export:

Aggregated footfall export
^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``footfall_impressions``: number of footfall impressions.
* ``footfall_presence_time``: cumulated presence time, in **tenths of seconds**.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=persons&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "footfall_presence_time":12,
                "footfall_impressions":1,
                "period_start":"2018-01-29 02:00:00",
                "location_id":4636
            },
            {
                "footfall_presence_time":0,
                "footfall_impressions":0,
                "period_start":"2018-01-29 03:00:00",
                "location_id":4636
            },
            {
                "footfall_presence_time":83,
                "footfall_impressions":3,
                "period_start":"2018-01-29 04:00:00",
                "location_id":4636
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }

.. _finest_vehicles_export:

Finest vehicles export
^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""

* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current vehicle event:

* ``type``: vehicle type. Possible values:
    * ``0``: unknown
    * ``1``: car
    * ``2``: bus
    * ``3``: truck and SUV
    * ``4``: van
    * ``5``: bike

* ``color``: vehicle color. Possible values:
    * ``0``: unknown
    * ``1``: white
    * ``2``: gray
    * ``3``: yellow
    * ``4``: red
    * ``5``: green
    * ``6``: blue
    * ``7``: black
* ``vehicle_presence_time``: vehicle presence time, in **tenths of seconds**.
* ``vehicle_impressions``: number of impressions (= the number of impressions per vehicle).
* ``impressions_per_vehicle``: number of impressions per vehicle.

Example
"""""""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=8264&start=2018-01-29T00:00:00&end=2018-01-29T02:00:00&data_type=vehicles&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "vehicle_presence_time":41,
                "period_start":"2018-01-29T00:00:27",
                "type":4,
                "location_id":8264,
                "color":null,
                "vehicle_impressions":1.83,
                "impressions_per_vehicle":1.83
            },
            {
                "vehicle_presence_time":54,
                "period_start":"2018-01-29T00:03:57",
                "type":3,
                "location_id":8264,
                "color":12356,
                "vehicle_impressions":1.72,
                "impressions_per_vehicle":1.72
            }
        ],
        "creation_date":"2018-01-29 09:24:18"
    }

.. _aggregated_vehicles_export:

Aggregated vehicles export
^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``vehicle_count``: number of vehicles.
* ``vehicle_presence_time``: cumulated presence time, in **tenths of seconds**.
* ``vehicle_impressions``: number of impressions.
* ``impressions_per_vehicle``: number of impressions per vehicle.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=vehicles&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "vehicle_presence_time":12,
                "vehicle_count":1,
                "period_start":"2018-01-29 02:00:00",
                "location_id":4636,
                "vehicle_impressions":1.72,
                "impressions_per_vehicle":1.72
            },
            {
                "vehicle_presence_time":0,
                "vehicle_count":0,
                "period_start":"2018-01-29 03:00:00",
                "location_id":4636,
                "vehicle_impressions":0,
                "impressions_per_vehicle":0
            },
            {
                "vehicle_presence_time":83,
                "vehicle_count":3,
                "period_start":"2018-01-29 04:00:00",
                "location_id":4636,
                "vehicle_impressions":6.04,
                "impressions_per_vehicle":2.01
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }


.. _finest_vehicles_footfall_export:

Finest footfall + vehicles export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Note
"""""""""""""
This api endpoint returns a combination of vehicles and persons. Each record being either a vehicle or a person, some keys will consequently be void.

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current vehicle or footfall event - see :ref:`data note`.
* ``type``: vehicle type (see "Finest vehicles export" for possible values).
* ``color``: vehicle color (see "Finest vehicles export" for possible values).
* ``vehicle_impressions``: number of impressions (= number of impressions per vehicle).
* ``vehicle_presence_time``: presence time of the current vehicle, in **tenths of seconds**.
* ``impressions_per_vehicle``: number of impressions per vehicle.
* ``footfall_presence_time``:  presence time of the current person, in **tenths of seconds**.
* ``tracking_mode``: the tracking mode used to detect the person (footfall records only).
* ``vr_id``: vidireports id (footfall records only).
* ``watcher_id``: vidireports id of the corresponding watcher record (footfall records only).
* ``watcher_start``: timestamp of the corresponding watcher record (footfall records only).

Example
"""""""
In this example, in a 3 min timeframe, we registered one vehicle (first record) and one person (second record).

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2021-11-01T09:03:00&end=2021-11-01T09:06:00&data_type=vehicles_footfall&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "type": 3,
                "color": 6,
                "location_id": 4636,
                "period_start": "2021-11-01T09:03:25",
                "vehicle_presence_time": 29,
                "vehicle_impressions": 1.85,
                "impressions_per_vehicle": 1.85,
                "footfall_presence_time": 0
            },
            {
                "type": 0,
                "color": 0,
                "location_id": 4636,
                "period_start": "2021-11-01T09:05:21",
                "vehicle_presence_time": 0,
                "vehicle_impressions": 0.0,
                "impressions_per_vehicle": 0.0,
                "footfall_presence_time": 85,
                "tracking_mode": 0,
                "vr_id": 108451,
                "watcher_id": 108452,
                "watcher_start": "2021-11-01T09:05:21"
            }
        ],
        "creation_date": "2021-12-07 17:30:28"
    }

.. _aggregated_vehicles_footfall_export:

Aggregated footfall + vehicles export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current aggregate - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``vehicle_count``: number of vehicles.
* ``vehicle_impressions``: number of vehicle impressions.
* ``vehicle_presence_time``: cumulated vehicle presence time, in **tenths of seconds**.
* ``impressions_per_vehicle``: average number of impressions per vehicle.
* ``footfall_impressions``: number of footfall impressions.
* ``footfall_presence_time``: cumulated footfall presence time, in **tenths of seconds**.
* ``total_impressions``: sum of footfall and vehicle impressions.
* ``total_presence_time``: total presence time : impressions per vehicle * vehicle_presence_time + footfall_presence_time.
* ``avg_presence_time``: average presence time for footfall and vehicles.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2021-11-01T09:00:00&end=2021-11-01T10:00:00&data_type=vehicles_footfall&time_resolution=30m'
    {
        "state":"finished",
        "data":[
            {
                "location_id": 4636,
                "vehicle_impressions": 155,
                "impressions_per_vehicle": 1.85,
                "period_start": "2021-11-01 09:00:00",
                "vehicle_count": 84,
                "vehicle_presence_time": 23569,
                "footfall_impressions": 2,
                "footfall_presence_time": 133,
                "total_presence_time": 43735,
                "total_impressions": 239,
                "avg_presence_time": 182
            },
            {
                "location_id": 4636,
                "vehicle_impressions": 187,
                "impressions_per_vehicle": 1.85,
                "period_start": "2021-11-01 09:30:00",
                "vehicle_count": 101,
                "vehicle_presence_time": 7634,
                "footfall_impressions": 1,
                "footfall_presence_time": 91,
                "total_presence_time": 14214,
                "total_impressions": 188,
                "avg_presence_time": 76
            },
            {
                "location_id": 4636,
                "vehicle_impressions": 0,
                "impressions_per_vehicle": 0.0,
                "period_start": "2021-11-01 10:00:00",
                "vehicle_count": 0,
                "vehicle_presence_time": 0,
                "footfall_impressions": 0,
                "footfall_presence_time": 0,
                "total_presence_time": 0,
                "total_impressions": 0,
                "avg_presence_time": 0
            }
        ],
        "creation_date": "2021-12-07 17:06:28"
    }

.. _impression_multiplier_iab_export:

Impression multiplier export (IAB formula)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current aggregate - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``vehicle_count``: number of vehicles.
* ``vehicle_presence_time``: cumulated presence time, in **tenths of seconds**.
* ``vehicle_impressions``: number of vehicle impressions.
* ``impressions_per_vehicle``: number of impressions per vehicle.
* ``footfall_impressions``: number of footfall impressions.
* ``footfall_presence_time``: cumulated footfall presence time, in **tenths of seconds**.
* ``im_footfall``: impression multiplier for footfall.
* ``im_vehicle``: impression multiplier for vehicles.
* ``im``: combined impression multiplier.
* ``backup_value``: if this contains "yes" it means a backup im value was calculated based on equivalent data of the previous week.
* ``analysis_window``: time window during which the analysis took place, in **tenths of seconds**.
* ``active``: whether the data source is currently active (the location, its site and its network are all active).

Note
""""

The only time resolution available for this export is 1h.
In case where the IM is zero during the daytime, an attempt is made to use a backup value instead, based eiter on historic data of the location or averaging similar locations.
The hourly Impression Multipliers are calculated following the recommendations of the Interactive Advertising Bureau, ie by following this formula:

Impressions x average dwell time / analysis window.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=im&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
              "location_id": 60628,
              "vehicle_impressions": 50,
              "impressions_per_vehicle": 1.85,
              "footfall_impressions": 76,
              "footfall_presence_time": 23482,
              "im": 0.79,
              "im_footfall": 0.65,
              "im_vehicle": 0.14,
              "analysis_window": 36000,
              "backup_value": "",
              "active": true,
              "period_start": "2021-11-14 21:00:00",
              "vehicle_count": 27,
              "vehicle_presence_time": 2696
            },
            {
              "location_id": 60628,
              "vehicle_impressions": 70,
              "impressions_per_vehicle": 1.94,
              "footfall_impressions": 49,
              "footfall_presence_time": 6662,
              "im": 0.4,
              "im_footfall": 0.19,
              "im_vehicle": 0.21,
              "analysis_window": 36000,
              "backup_value": "yes",
              "active": true,
              "period_start": "2021-11-14 22:00:00",
              "vehicle_count": 36,
              "vehicle_presence_time": 3989
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }

.. _impression_multiplier_iab_nobackup_export:

Impression multiplier export (IAB formula) - no backup
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Note
""""

The syntax to request this export and the returned fields are identical to the standard IM IAB export, the only difference is there are no backup values used.


.. _impression_multiplier_ots_export:

Impression multiplier export (OTS formula)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current aggregate - see :ref:`data note`.

And the following metrics, which apply to the current aggregate:

* ``ots_count``: cumulated number of OTS.
* ``watcher_count``: cumulated number of watchers.
* ``watcher_dwell_time``: cumulated watcher dwell time, in **tenths of seconds**.
* ``watcher_attention_time``: cumulated watcher attention time, in **tenths of seconds**.
* ``im``: impression multiplier.
* ``backup_value``: if this contains "yes" it means a backup im value was calculated based on equivalent data of the previous week.
* ``analysis_window``: time window during which the analysis took place, in **tenths of seconds**.
* ``active``: whether the data source is currently active (the location, its site and its network are all active).

Note
""""

This export needs a time resolution: ``finest`` is not available.
In case where the IM is zero during the daytime, an attempt is made to use a backup value instead, based eiter on historic data of the location or averaging similar locations.
The hourly Impression Multipliers are calculated using the OTS.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=im_ots&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
              "location_id": 60628,
              "ots_count": 412,
              "watcher_count": 137,
              "watcher_dwell_time": 23482,
              "watcher_attention_time": 15230,
              "im": 0.79,
              "analysis_window": 36000,
              "backup_value": "",
              "active": true,
              "period_start": "2021-11-14 21:00:00"
            },
            {
              "location_id": 60628,
              "ots_count": 288,
              "watcher_count": 96,
              "watcher_dwell_time": 6662,
              "watcher_attention_time": 4120,
              "im": 0.4,
              "analysis_window": 36000,
              "backup_value": "yes",
              "active": true,
              "period_start": "2021-11-14 22:00:00"
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }

.. _impression_multiplier_ots_nobackup_export:

Impression multiplier export (OTS formula) - no backup
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Note
""""

The syntax to request this export and the returned fields are identical to the standard IM OTS export, the only difference is there are no backup values used.


.. _targeted_im_export:

Targeted IM export
^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current aggregate - see :ref:`data note`.
* ``im``: combined impression multiplier

For each of the age brackets ``12_17``, ``18_24``, ``25_34``, ``35_44``, ``45_54``, ``55_64`` and ``65_plus``, three IM values are provided:

* ``all_age_<bracket>_im``: impression multiplier for the age bracket, both genders.
* ``male_age_<bracket>_im``: impression multiplier for males in the age bracket.
* ``female_age_<bracket>_im``: impression multiplier for females in the age bracket.

For example, the ``35_44`` bracket yields ``all_age_35_44_im``, ``male_age_35_44_im`` and ``female_age_35_44_im``.

Finally, the multiplier is also totalled per gender across all age brackets:

* ``male_total_im``: impression multiplier for all males.
* ``female_total_im``: impression multiplier for all females.

Note
""""

This export needs a time resolution: ``finest`` is not available.
The ``average_content_duration`` optional argument may be used with this export.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=1234&start=2018-01-29T12:00:00&end=2018-01-29T13:59:59&data_type=targeted_im&time_resolution=1h'
    {
        "state": "finished",
        "creation_date": "2018-01-29 17:55:13",
        "data": [
            {
                "location_id": 1234,
                "im": 0.9,
                "all_age_12_17_im": 0.028,
                "male_age_12_17_im": 0.028,
                "female_age_12_17_im": 0.0,
                "all_age_18_24_im": 0.0,
                "male_age_18_24_im": 0.0,
                "female_age_18_24_im": 0.0,
                "all_age_25_34_im": 0.1125,
                "male_age_25_34_im": 0.1125,
                "female_age_25_34_im": 0.0,
                "all_age_35_44_im": 0.3938,
                "male_age_35_44_im": 0.1688,
                "female_age_35_44_im": 0.225,
                "all_age_45_54_im": 0.1688,
                "male_age_45_54_im": 0.1406,
                "female_age_45_54_im": 0.028,
                "all_age_55_64_im": 0.1969,
                "male_age_55_64_im": 0.1688,
                "female_age_55_64_im": 0.028,
                "all_age_65_plus_im": 0.0,
                "male_age_65_plus_im": 0.0,
                "female_age_65_plus_im": 0.0,
                "male_total_im": 0.6188,
                "female_total_im": 0.2813,
                "period_start": "2018-01-29 12:00:00",
                "period_start_date": "2018-01-29",
                "period_start_time": "12:00:00"
            },
            {
                "location_id": 1234,
                "im": 0.63,
                "all_age_12_17_im": 0.0274,
                "male_age_12_17_im": 0.0274,
                "female_age_12_17_im": 0.0,
                "all_age_18_24_im": 0.0274,
                "male_age_18_24_im": 0.0274,
                "female_age_18_24_im": 0.0,
                "all_age_25_34_im": 0.1096,
                "male_age_25_34_im": 0.0548,
                "female_age_25_34_im": 0.0548,
                "all_age_35_44_im": 0.1096,
                "male_age_35_44_im": 0.0822,
                "female_age_35_44_im": 0.0274,
                "all_age_45_54_im": 0.2465,
                "male_age_45_54_im": 0.1643,
                "female_age_45_54_im": 0.0822,
                "all_age_55_64_im": 0.0822,
                "male_age_55_64_im": 0.0822,
                "female_age_55_64_im": 0.0,
                "all_age_65_plus_im": 0.0274,
                "male_age_65_plus_im": 0.0274,
                "female_age_65_plus_im": 0.0,
                "male_total_im": 0.4657,
                "female_total_im": 0.1643,
                "period_start": "2018-01-29 13:00:00",
                "period_start_date": "2018-01-29",
                "period_start_time": "13:00:00"
            }
        ]
    }


.. _product_sales_by_demographics_export:

Product sales by demographics export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``estimated_sales``: total estimated sales.
* ``product``: name of the product.
* ``product_touches``: number of times the product was touched.
* ``put_back``: number of times the product was put back.
* ``adult_female``: estimated sales for adult female, only available on aggregated export.
* ``adult_male``: estimated sales for adult male, only available on aggregated export.
* ``child_female``: estimated sales for child female, only available on aggregated export.
* ``child_male``: estimated sales for child female, only available on aggregated export.
* ``senior_female``: estimated sales for senior female, only available on aggregated export.
* ``senior_male``: estimated sales for senior male, only available on aggregated export.
* ``young_adult_female``: estimated sales for young adult female, only available on aggregated export.
* ``young_adult_male``: estimated sales for young adult male, only available on aggregated export.
* ``masked``: estimated sales for masked or unknown demographics, only available on aggregated export.
* ``gender``: numeric identifier for gender, only available on finest export. Possible values:

    * ``0``: unknown
    * ``1``: male
    * ``2``: female

* ``age_bracket``: numeric identifier for age group, only available on finest export. Possible values:

    * ``0``: unknown
    * ``1``: child
    * ``2``: young adult
    * ``3``: adult
    * ``4``: senior


Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=92304&start=2023-02-22T09:00:00&end=2023-02-23T18:00:00&data_type=pmp_sales_by_demographics&time_resolution=1h'
    {
    "creation_date": "2023-03-21 10:48:52",
    "data": [
        {
            "adult_female": 6,
            "adult_male": 8,
            "child_female": 0,
            "child_male": 0,
            "estimated_sales": 28,
            "location_id": 92304,
            "masked": 3,
            "period_start": "2023-02-22T10:00:00",
            "product": "Colour",
            "product_touches": 65,
            "put_back": 37,
            "senior_female": 0,
            "senior_male": 0,
            "young_adult_female": 0,
            "young_adult_male": 11
        },
        {
            "adult_female": 3,
            "adult_male": 9,
            "child_female": 0,
            "child_male": 0,
            "estimated_sales": 29,
            "location_id": 92304,
            "masked": 4,
            "period_start": "2023-02-22T10:00:00",
            "product": "Repair",
            "product_touches": 66,
            "put_back": 37,
            "senior_female": 0,
            "senior_male": 0,
            "young_adult_female": 0,
            "young_adult_male": 13
        },
        {
            "adult_female": 0,
            "adult_male": 0,
            "child_female": 0,
            "child_male": 0,
            "estimated_sales": 0,
            "location_id": 92304,
            "masked": 0,
            "period_start": "2023-02-23T18:00:00",
            "product": "Thicken",
            "product_touches": 0,
            "put_back": 0,
            "senior_female": 0,
            "senior_male": 0,
            "young_adult_female": 0,
            "young_adult_male": 0
        }
    ],
    "state": "finished"
    }


.. _product_sales_funnel_export:

Product sales funnel export
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``dwell_time_in_tenths_of_sec``: dwell time in **tenths of seconds**.
* ``attention_time_in_tenths_of_sec``: attention time in **tenths of seconds**.
* ``estimated_sales``: number of estimated sales.
* ``product_touches``: number of product touches.
* ``put_back``: number of times a product was put back.
* ``watcher_count``: number of watchers, only available in aggregated export.
* ``product``: name of the product, only available in finest export.
* ``poi_by_passers``: number of POI by passers.
* ``gender``: numeric identifier for gender. Possible values:

    * ``0``: unknown
    * ``1``: male
    * ``2``: female

* ``age``: numeric identifier for age group. Possible values:

    * ``0``: unknown
    * ``1``: child
    * ``2``: young adult
    * ``3``: adult
    * ``4``: senior


Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=92304&start=2023-02-22T09:00:00&end=2023-02-23T18:00:00&data_type=pmp_sales_funnel&time_resolution=1h'
    {
    "creation_date": "2023-03-21 10:48:52",
    "data": [
        {
            "age": 3,
            "attention_time_in_tenths_of_sec": 2902,
            "dwell_time_in_tenths_of_sec": 4690,
            "estimated_sales": 22,
            "gender": 1,
            "location_id": 92304,
            "period_start": "2023-02-22T10:00:00",
            "product_touches": 25,
            "put_back": 3,
            "watcher_count": 7
        },
        {
            "age": 3,
            "attention_time_in_tenths_of_sec": 1560,
            "dwell_time_in_tenths_of_sec": 2271,
            "estimated_sales": 12,
            "gender": 2,
            "location_id": 92304,
            "period_start": "2023-02-22T10:00:00",
            "product_touches": 12,
            "put_back": 0,
            "watcher_count": 6
        },
        {
            "age": 2,
            "attention_time_in_tenths_of_sec": 4407,
            "dwell_time_in_tenths_of_sec": 7134,
            "estimated_sales": 40,
            "gender": 1,
            "location_id": 92304,
            "period_start": "2023-02-22T10:00:00",
            "product_touches": 55,
            "put_back": 15,
            "watcher_count": 11
        }
    ],
    "state": "finished"
    }


.. _compass_export:

Compass export
^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``location_name``: name of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``ots_count_impressions``: number of OTS counted for this segment.
* ``effective_ots_count``: number of OTS counted for this segment, considering only east, west, south, south_west and south_west.
* ``nearby_ots_count_impressions``: number of nearby OTS counted for this segment.
* ``presence_total``: presence time in seconds.
* ``far``: presence time ratio spent in far range.
* ``mid_range``: presence time ratio spent in mid range.
* ``near``: presence time ratio spent in near range.
* ``north``: percentage of the ots_count_impressions that was detected as going to the north.
* ``north_east``: percentage of the ots_count_impressions that was detected as going to the north east.
* ``north_west``: percentage of the ots_count_impressions that was detected as going to the north west.
* ``south``: percentage of the ots_count_impressions that was detected as going to the south.
* ``south_east``: percentage of the ots_count_impressions that was detected as going to the south east.
* ``south_west``: percentage of the ots_count_impressions that was detected as going to the south west.
* ``west``: percentage of the ots_count_impressions that was detected as going to the west.
* ``east``: percentage of the ots_count_impressions that was detected as going to the east.


Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=92304&start=2023-02-22T09:00:00&end=2023-02-23T18:00:00&data_type=compass&time_resolution=1h'
    {
    "creation_date": "2023-03-21 10:48:52",
    "data": [
        {
            "east": "0.242",
            "far": "0.000",
            "location_id": 92304,
            "location_name": "Store entrance",
            "mid_range": "0.922",
            "near": "0.078",
            "north": "0.273",
            "north_east": "0.106",
            "north_west": "0.061",
            "ots_count_impressions": 77,
            "effective_ots_count": 43,
            "nearby_ots_count_impressions": 64,
            "presence_total": 502,
            "period_start": "2025-04-02 19:00:00",
            "period_start_date": "2025-04-02",
            "period_start_time": "19:00:00",
            "south": "0.288",
            "south_east": "0.000",
            "south_west": "0.015",
            "west": "0.015"
        },
        {
            "east": "0.000",
            "far": "0.000",
            "location_id": 92304,
            "location_name": "Store entrance",
            "mid_range": "0.782",
            "near": "0.218",
            "north": "0.318",
            "north_east": "0.045",
            "north_west": "0.045",
            "ots_count_impressions": 19,
            "effective_ots_count": 11,
            "nearby_ots_count_impressions": 15,
            "presence_total": 307,
            "period_start": "2025-04-02 20:00:00",
            "period_start_date": "2025-04-02",
            "period_start_time": "20:00:00",
            "south": "0.318",
            "south_east": "0.091",
            "south_west": "0.136",
            "west": "0.045"
        }
    ],
    "state": "finished"
    }


.. _content_plays_export:

Content plays export
^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""
* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for data aggregation - see :ref:`data note`.
* ``content_id``: identifier of the content played.

And the following metrics, which apply to the current aggregate:

* ``content_duration``: cumulated play duration of the content, in seconds.
* ``plays``: how many times the content was played.

Example
"""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=4636&start=2018-01-29T02:00:00&end=2018-01-29T04:59:59&data_type=content_plays&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "content_duration":60,
                "content_id":"content one",
                "location_id":4636,
                "period_start":"2018-01-29 02:00:00",
                "plays":12
            },
            {
                "content_duration":110,
                "content_id":"content one",
                "location_id":4636,
                "period_start":"2018-01-29 03:00:00",
                "plays":22
            },
            {
                "content_duration":165,
                "content_id":"content one",
                "location_id":4636,
                "period_start":"2018-01-29 04:00:00",
                "plays":33
            }
        ],
        "creation_date":"2018-01-29 10:06:09"
    }

.. _retail_analytics_footfall:

Retail analytics zones footfall export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Expected keys
"""""""""""""

* ``location_id``: unique numeric identifier of the data source.
* ``period_start``: starting date and time for the current footfall event - see :ref:`data note`.
* ``footfall_presence_time``: presence time of the current person, in **tenths of seconds**.
* ``vr_id``: vidireports id.
* ``watcher_id``: vidireports id of the corresponding watcher record.
* ``watcher_start``: timestamp of the corresponding watcher record.
* ``tracking_mode``: the tracking mode used to detect the person.
* ``nb_visits``: number of registered zone visits
* ``visits``: the visits data, each entry containing the zone ``id``, the zone ``name``, and a set of ``timings`` (start and duration both in milliseconds), start relative to period_start
* ``nb_clips``: number of registered clip views
* ``clips``: the clip view data, each entry containing the zone ``id``, the zone ``name``, and a set of ``timings`` (start and duration both in milliseconds), start relative to period_start
* ``nb_doorpass``: number of registered door passes
* ``doorpass``: the door pass data, each entry containing the zone ``id``, the zone ``name``, and a set of ``timings`` (start and duration both in milliseconds), start relative to period_start


Example
"""""""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=8264&start=2018-01-29T00:00:00&end=2018-01-29T02:00:00&data_type=retail_analytics_footfall&time_resolution=finest'
    {
        "state":"finished",
        "data":[
            {
                "location_id": 136558,
                "tracking_mode": 0,
                "vr_id": 108451,
                "watcher_id": 108452,
                "watcher_start": "2025-12-23T12:59:04.208000",
                "visits": [
                    {
                        "id": 60,
                        "name": "Checkout zone",
                        "timings": [
                            {
                                "start": 0,
                                "duration": 40984
                            }
                        ]
                    }
                ],
                "nb_visits": 1.0,
                "clips": [
                    {
                        "id": 72,
                        "name": "Endcap display",
                        "timings": [
                            {
                                "start": 1200,
                                "duration": 5300
                            }
                        ]
                    }
                ],
                "nb_clips": 1.0,
                "doorpass": [
                    {
                        "id": 85,
                        "name": "Main entrance",
                        "timings": [
                            {
                                "start": 0,
                                "duration": 120
                            }
                        ]
                    }
                ],
                "nb_doorpass": 1.0,
                "period_start": "2025-12-23T12:59:04",
                "period_start_date": "2025-12-23",
                "period_start_time": "12:59:04",
                "footfall_presence_time": 410
            },
            {
                "location_id": 136558,
                "tracking_mode": 0,
                "vr_id": 108956,
                "watcher_id": 0,
                "watcher_start": null,
                "visits": [
                    {
                        "id": 61,
                        "name": "Aisle 3",
                        "timings": [
                            {
                                "start": 200,
                                "duration": 2495
                            }
                        ]
                    },
                    {
                        "id": 60,
                        "name": "Checkout zone",
                        "timings": [
                            {
                                "start": 0,
                                "duration": 134
                            }
                        ]
                    }
                ],
                "nb_visits": 2.0,
                "period_start": "2025-12-23T12:59:58",
                "period_start_date": "2025-12-23",
                "period_start_time": "12:59:58",
                "footfall_presence_time": 27
            }
        ],
        "creation_date":"2018-01-29 09:24:18"
    }


.. _retail_analytics_footfall_aggregated:

Retail analytics zones footfall (aggregated) export
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Per-zone aggregation of the retail analytics footfall, with one line per location, zone and time bucket. Only aggregated time resolutions are supported (``finest`` is not available). Only regular and carpet zones are reported; doorway zones, which record passages rather than dwell, are excluded.

Expected keys
"""""""""""""

* ``location_id``: unique numeric identifier of the data source.
* ``zone_id``: unique numeric identifier of the retail analytics zone.
* ``zone_name``: name of the zone, as set in its definition.
* ``period_start_date``: starting date of the aggregation bucket - see :ref:`data note`.
* ``period_start_time``: starting time of the aggregation bucket.
* ``total_impressions``: total number of footfalls recorded at the location during the bucket, regardless of which zone they entered.
* ``nb_visits``: number of zone visits recorded during the bucket.
* ``total_dwell_duration``: cumulated dwell time of all visits to the zone, in **seconds**.
* ``dwell_threshold``: the presence threshold configured for the zone (the minimum presence for a qualified visit), in **seconds**.
* ``nb_visits_above_threshold``: number of qualified visits, i.e. visits where at least one presence interval reaches the zone threshold.
* ``total_dwell_above_threshold``: cumulated dwell time of the presence intervals that reach the zone threshold, in **seconds**.


Example
"""""""""""

 ::

    curl -u USERNAME:AUTH_TOKEN 'https://vidicenter.quividi.com/api/v1/data/?locations=136558&start=2025-12-23T12:00:00&end=2025-12-23T13:59:59&data_type=retail_analytics_footfall_aggregated&time_resolution=1h'
    {
        "state":"finished",
        "data":[
            {
                "location_id": 136558,
                "zone_id": 60,
                "zone_name": "Entrance",
                "period_start_date": "2025-12-23",
                "period_start_time": "12:00:00",
                "total_impressions": 42,
                "nb_visits": 18,
                "total_dwell_duration": 233.7,
                "dwell_threshold": 4.0,
                "nb_visits_above_threshold": 11,
                "total_dwell_above_threshold": 198.4
            },
            {
                "location_id": 136558,
                "zone_id": 61,
                "zone_name": "Promo carpet",
                "period_start_date": "2025-12-23",
                "period_start_time": "12:00:00",
                "total_impressions": 42,
                "nb_visits": 7,
                "total_dwell_duration": 51.2,
                "dwell_threshold": 3.0,
                "nb_visits_above_threshold": 4,
                "total_dwell_above_threshold": 39.6
            }
        ],
        "creation_date":"2025-12-23 14:05:11"
    }


Placeholder data and null values
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The API will try to fill "missing" lines with placeholder values. Let's say you ask for the OTS data day by day for a location, on a two-day period. The data returned may look like this::

    [
        {
            "duration": 86400.0,
            "location_id": 1234,
            "ots_count": 504,
            "watcher_count": 156,
            "period_start": "2016-04-29 00:00:00"
        },
        {
            "duration": null,
            "location_id": 1234,
            "ots_count": null,
            "watcher_count": null,
            "period_start": "2016-04-30 00:00:00"
        }
    ]

The first line looks normal. The second line has ``null`` values for the three metrics `duration`, `ots_count` and `watcher_count`. This means that we don't have any data for the concerned period. Rather than omitting the line from the results, we add a placeholder line with ``null`` values.


Continue to :ref:`clip_metadata`
