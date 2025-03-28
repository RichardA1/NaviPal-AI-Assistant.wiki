## Push Text-to-speech (TTS) to the speaker:
Note: this is code that would be used in an Automation or Script for Home assistant
Here is an example for the YAML code for simple text to speech:
```yaml
action: tts.speak
data:
  message: It is time #The message you want to send
  language: en-US
  media_player_entity_id: media_player.boo #The media player you want to target
  options:
    voice: DavisNeural #This is for the voice you want to use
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