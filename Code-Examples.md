## Push Text-to-speech (TTS) to the speaker:
Note: this is code that would be used in an Automation or Script for Home assistant
Here is an example for the YAML code for simple text to speech:
```yaml
action: tts.speak
data:
  message: It is time #The message you want to send
  language: en-US
  media_player_entity_id: media_player.navipals_box_media_player #The media player you want to target
  options:
    voice: SteffanNeural #This is for the voice you want to use
target:
  entity_id: tts.home_assistant_cloud
```

You can also use templates in the "message:" section:
```yaml
data:
  message: It is {{ now().strftime('%-I:%M %p') }}
```

## Scripts:
### Announce My Tasks
```sequence:
  - action: todo.get_items
    metadata: {}
    data:
      status: needs_action
    target:
      entity_id: todo.my_tasks
    response_variable: tasks
  - action: tts.speak
    data:
      cache: false
      media_player_entity_id: media_player.navipals_box_media_player
      language: en-US
      options:
        voice: SteffanNeural
      message: |-
        {% set list_length = tasks | count %} {% set ns = namespace(i = 0)
            %} {%- if tasks["todo.my_tasks"]["items"] %}
              You have the following active reminders...
              {% for item in tasks["todo.my_tasks"]["items"] %}
                {% if ns.i < list_length %}
                  {{ item.summary }}
                  {% set ns.i = ns.i + 1 %}
                {% else %}
                  {{ item.summary }},
                {% endif %}
              {% endfor %}
            {% else %}
              You don't have any active reminders today!
            {% endif %}
    target:
      entity_id: tts.home_assistant_cloud
alias: Announce My Tasks
description: ""
```
###Get Weather info
```
alias: Get Weather info
sequence:
  - metadata: {}
    data:
      type: daily
    target:
      entity_id: weather.home
    response_variable: daily
    action: weather.get_forecasts
  - data:
      entity_id: media_player.navipals_box_media_player
      message: >-
        Conditions are {{ states('weather.home') }} outside. The temperature is 
        {{ daily['weather.home'].forecast[0].temperature }}  degrees and a low
        of  {{ daily['weather.home'].forecast[0].templow }} , with humidity of 
        {{ daily['weather.home'].forecast[0].humidity }}% , wind speed of  {{
        daily['weather.home'].forecast[0].wind_speed }}  miles per hour and a 
        {{ daily['weather.home'].forecast[0].precipitation }}%  chance of rain.
      options:
        voice: SteffanNeural
      cache: true
    action: tts.cloud_say
description: ""
icon: mdi:weather-cloudy
```
###
```
alias: Schedule check
sequence:
  - metadata: {}
    data:
      start_date_time: "{{ (now() | as_datetime + timedelta(minutes=0))  }}"
      end_date_time: "{{ (now() | as_datetime + timedelta(minutes=1440))  }}"
    target:
      entity_id:
        - calendar.richardalbritton_gmail_com
        - calendar.family
    response_variable: agenda
    action: calendar.get_events
  - metadata: {}
    data: {}
    action: tts.clear_cache
  - data:
      entity_id: media_player.navipals_box_media_player
      message: >-
        {% set list_length = agenda | count %} {% set nsa = namespace(i = 0) %}
        {%- if agenda["calendar.richardalbritton_gmail_com"]["events"] %}
          You have the following events scheduled today...
          {% for item in agenda["calendar.richardalbritton_gmail_com"]["events"] %}
            {% if nsa.i < list_length %}
              Starting at {{ as_timestamp(item.start) | timestamp_custom('%I:%M %p') }}, you have
              {{ item.summary }}
              {% set nsa.i = nsa.i + 1 %}
            {% else %}
               Starting at {{ as_timestamp(item.start) | timestamp_custom('%I:%M %p') }}, you have
               {{ item.summary }},
            {% endif %}
          {% endfor %}
        {% else %}
          You don't have any personal events today!
        {% endif %}

        {% set list_length = agenda | count %} {% set nsa = namespace(i = 0) %}
        {%- if agenda["calendar.family"]["events"] %}
          Here are the family events scheduled today...
          {% for item in agenda["calendar.family"]["events"] %}
            {% if nsa.i < list_length %}
              Starting at {{ as_timestamp(item.start) | timestamp_custom('%I:%M %p') }}, you have
              {{ item.summary }}
              {% set nsa.i = nsa.i + 1 %}
            {% else %}
               Starting at {{ as_timestamp(item.start) | timestamp_custom('%I:%M %p') }}, you have
               {{ item.summary }},
            {% endif %}
          {% endfor %}
        {% else %}
          
        {% endif %}
      options:
        voice: SteffanNeural
      cache: true
    action: tts.cloud_say
    enabled: true
description: ""
icon: mdi:clock-time-eight-outline
fields: {}
```