You can configure how the plugin behaves by editing the config.yml file, which is located in your server’s plugins/DamageTracker/ folder.

**Boss Configuration**
Each boss has a dedicated configuration section. You can customize the victory message, the number of top players shown, and the format of the messages. Below is an example configuration for a boss:

![image](https://github.com/user-attachments/assets/e83c77fb-b9a2-4d0d-ad1c-1b8e121a7420)



**victory_message:** The message displayed in chat when the boss is defeated. You can use color codes and special formatting like gradients.

**top_players_to_show:** Sets the number of top players to show in the ranking.

**top_players_format:** Customize the message format for each position. Variables you can use include {player_name}, {damage}, and {prefix}.

**damage_display:** Defines whether damage is shown as a percentage or numeric value.



# **Default Configuration**

If a boss is missing a specific configuration, the plugin will use default settings defined in the **default_boss_config** section:
![image](https://github.com/user-attachments/assets/536efd66-6924-4c26-bb96-a005eaab2857)




