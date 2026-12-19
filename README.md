# media_player.template

media_player template for Home Assistant

[![GitHub Release][releases-shield]][releases]
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg?style=for-the-badge)](https://github.com/hacs/integration)
![hacs_installations](https://raw.githubusercontent.com/golles/ha-active-installation-badges/main/badges/media_player_template.svg)
[![License][license-shield]](LICENSE.md)

![Project Maintenance][maintenance-shield]
[![GitHub Activity][commits-shield]][commits]

[![Community Forum][forum-shield]][forum]

Current implemented features:

- on_action
- off_action
- play_action
- play_pause_action
- stop_action
- pause_action
- next_action
- previous_action
- volume_up_action
- volume_down_action
- mute_action
- source list
- current source
- title
- artist
- album
- current volume
- set_volume action
- play_media action (not tested)
- app_id_template
- app_name_template
- media_content_type_template
- media_image_url_template
- media_image_url_remotely_accessible
- media_episode_template
- media_season_template
- media_series_title_template
- media_album_artist_template
- current_is_muted_template
- device_class

media_content_type_template can be one of the following values:

- tv_show
- music
- movie
- video

based on this value other parameters are shown ex artist is only shown when type is music

## Variables used:

set_volume:

- {volume}

mute:

- {is_muted}

play_media:

- {media_type}
- {media_id}

## Preview config:

```yaml
media_player:
  - platform: media_player_template
    media_players:
      receiver:
        friendly_name: Receiver
        device_class: receiver
        current_source_template: "{{ states('input_text.selected_source') }}"
        value_template: >
          {% if is_state("input_boolean.receiver_on", "on") -%}
            on
          {%- else -%}
            off
          {%- endif %}
        turn_on:
          service: switch.turn_on
          data_template:
            entity_id: switch.receiver_on
        turn_off:
          service: switch.turn_on
          data_template:
            entity_id: switch.receiver_off
        volume_up:
          service: switch.turn_on
          data_template:
            entity_id: switch.volume_up
        volume_down:
          service: switch.turn_on
          data_template:
            entity_id: switch.vol
        inputs:
          source 1:
            service: input_boolean.turn_on
            data_template:
              entity_id: input_boolean.source_1
          source 2:
            service: input_boolean.turn_on
            data_template:
              entity_id: input_boolean.source_2
        set_volume:
          service: input_text.set_value
          data:
            entity_id: input_text.selected_volume
            value: "{{volume}}"
        mute:
          service: input_number.set_value
          data:
            entity_id: input_number.selected_is_muted
            value: "{{is_muted}}"
        current_is_muted_template: >
          {{ states('input_boolean.is_muted') }}
        app_id_template: "{{ states('input_text.app_id') }}"
        app_name_template: "{{ states('input_text.app_name') }}"
        album_art_template: "{{ states('input_text.album_art') }}"
        title_template: "{{ states('input_text.title') }}"
        album_template: "{{ states('input_text.album') }}"
        artist_template: "{{ states('input_text.artist') }}"
```

### Proxying another media player

All of these settings are optional. Inside a player definition:

```yaml
assumed_state: true
browse_media_entity: media_player.android_tv_remote
current_position_template: "{{ state_attr('media_player.cast', 'media_position') }}"
media_position_updated_at_template: "{{ state_attr('media_player.cast', 'media_position_updated_at') }}"
media_content_id_template: "{{ state_attr('media_player.cast', 'media_content_id') }}"
media_track_template: "{{ state_attr('media_player.cast', 'media_track') }}"
source_list_template: "{{ state_attr('media_player.adb', 'source_list') }}"
select_source:
  action: media_player.select_source
  target:
    entity_id: media_player.adb
  data:
    source: "{{ source }}"
```

Use `source_list_template` and `select_source` together for dynamic inputs.
Set `browse_media_entity` to the player providing the library and configure
`play_media` to handle the selected item. Playback actions receive
`media_type`, `media_id` and any additional arguments passed to `play_media`.

Home Assistant chooses the controls in the standard more-info dialog from the
entity's capabilities. Configure `volume_up` and `volume_down` and omit
`set_volume` for step buttons. Add `mute` for the mute button. Enable
`assumed_state` for devices whose state is uncertain and configure their
separate power and playback actions.

[commits-shield]: https://img.shields.io/github/commit-activity/m/Sennevds/media_player.template?style=for-the-badge
[commits]: https://github.com/sennevds/media_player.template/commits/master
[forum-shield]: https://img.shields.io/badge/community-forum-brightgreen.svg?style=for-the-badge
[forum]: https://community.home-assistant.io/t/media-player-template/203062
[license-shield]: https://img.shields.io/github/license/sennevds/media_player.template.svg?style=for-the-badge
[maintenance-shield]: https://img.shields.io/maintenance/yes/2025.svg?style=for-the-badge
[releases-shield]: https://img.shields.io/github/release/sennevds/media_player.template.svg?style=for-the-badge
[releases]: https://github.com/sennevds/media_player.template/releases
