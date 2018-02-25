<pre>
package me.teknight.elytra_plugin;

import java.text.DecimalFormat;

import org.bukkit.Bukkit;
import org.bukkit.GameMode;
import org.bukkit.Location;
import org.bukkit.Sound;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerDropItemEvent;
import org.bukkit.event.player.PlayerMoveEvent;
import org.bukkit.event.player.PlayerQuitEvent;
import org.bukkit.potion.PotionEffectType;

public class elytra_movement
implements Listener {
    static final String win_message = "\u00a7aYay you completed the map! GZ\u00a7r";
    static final String win_message_multi = "\u00a7aYay you completed the multimap! GZ\u00a7r";
    static final String lose_message = "\u00a7eOh you didn't complete... how sad :-(\u00a7r";

    @EventHandler
    public void onPlayerMove(PlayerMoveEvent event) {
        int player_playing_idx = plugin_memory.player_playing(event.getPlayer());
        if (player_playing_idx == -1) {
            return;
        }
        event.getPlayer().removePotionEffect(PotionEffectType.JUMP);
        event.getPlayer().removePotionEffect(PotionEffectType.SPEED);
        if (event.getPlayer().getFallDistance() != 0.0f && !plugin_memory.current_playing_players.get((int)player_playing_idx).started && System.currentTimeMillis() - plugin_memory.current_playing_players.get((int)player_playing_idx).join_time > 1500) {
            plugin_memory.current_playing_players.get((int)player_playing_idx).started = true;
        }
        if (plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx).checkpoints.size() <= plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint) {
            return;
        }
        Location plr_loc = event.getPlayer().getLocation();
        if (plr_loc.distance(plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx).checkpoints.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint).get((int)0).loc) < 12.0) {
            for (loc_points location : plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx).checkpoints.get(plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint)) {
                if (plr_loc.distance(location.loc) >= (event.getPlayer().getVelocity().length() * 1.0 > 1.0 ? event.getPlayer().getVelocity().length() * 1.0 : 1.0)) continue;
                if (plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint == 0 && !plugin_memory.current_playing_players.get((int)player_playing_idx).mm_started) {
                    plugin_memory.current_playing_players.get((int)player_playing_idx).start_time = System.currentTimeMillis();
                }
                if (location.loc_type == plugin_memory.location_types.BLOCK_BOOST) {
                    event.getPlayer().setVelocity(event.getPlayer().getVelocity().add(event.getPlayer().getLocation().getDirection().multiply(event.getPlayer().getVelocity().length() * 1.0)));
                }
                if (location.loc_type == plugin_memory.location_types.BLOCK_SLOW) {
                    event.getPlayer().setVelocity(event.getPlayer().getVelocity().multiply(0.5));
                }
                event.getPlayer().playSound(event.getPlayer().getLocation(), Sound.ENTITY_SNOWMAN_SHOOT, 1.0f, 1.0f);
                event.getPlayer().sendMessage("Went through \u00a7a" + ++plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint + "\u00a7r / \u00a7a" + plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx).checkpoints.size() + "\u00a7r checkpoints!");
                if (plugin_memory.current_playing_players.get((int)player_playing_idx).current_checkpoint == plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx).checkpoints.size()) {
                    if (plugin_memory.current_playing_players.get((int)player_playing_idx).mm.size() != 0) {
                        plugin_memory.current_playing_players.get((int)player_playing_idx).mm_started = true;
                        plugin_memory.current_playing_players.get((int)player_playing_idx).mm.remove(0);
                        if (plugin_memory.current_playing_players.get((int)player_playing_idx).mm.size() == 0) {
                            DecimalFormat df = new DecimalFormat("0.00");
                            long end_time = System.currentTimeMillis() - plugin_memory.current_playing_players.get((int)player_playing_idx).start_time;
                            plugin_memory.current_playing_players.get((int)player_playing_idx).restart = false;
                            plugin_memory.add_to_mm_highscore(plugin_memory.current_playing_players.get((int)player_playing_idx).mm_idx, end_time, event.getPlayer().getDisplayName());
                            Bukkit.broadcastMessage((String)(event.getPlayer().getDisplayName() + " ended multimap: \u00a7b" + plugin_memory.multimaps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).mm_idx).multimap_name + "\u00a7r in time: \u00a7a" + df.format((double)end_time / 1000.0) + "\u00a7r"));
                            event.getPlayer().sendMessage("Highscores for this map:");
                            for (int i = 0; i < plugin_memory.multimaps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).mm_idx).highscore.size(); ++i) {
                                event.getPlayer().sendMessage("" + (i + 1) + ". " + df.format((double)plugin_memory.multimaps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).mm_idx).highscore.get((int)i).time / 1000.0) + " " + plugin_memory.multimaps.get((int)plugin_memory.current_playing_players.get((int)player_playing_idx).mm_idx).highscore.get((int)i).name);
                            }
                            elytra_movement.player_end(player_playing_idx, "\u00a7aYay you completed the multimap! GZ\u00a7r");
                            event.getPlayer().playSound(event.getPlayer().getLocation(), Sound.ENTITY_FIREWORK_TWINKLE, 1.0f, 1.0f);
                        } else {
                            plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx = plugin_memory.current_playing_players.get((int)player_playing_idx).mm.get(0);
                            elytra_movement.player_end(player_playing_idx, "\u00a7aYay you completed this level, only \u00a7b" + plugin_memory.current_playing_players.get((int)player_playing_idx).mm.size() + "\u00a7a levels back!\u00a7r");
                        }
                    } else {
                        DecimalFormat df = new DecimalFormat("0.00");
                        long end_time = System.currentTimeMillis() - plugin_memory.current_playing_players.get((int)player_playing_idx).start_time;
                        int map_idx = plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx;
                        plugin_memory.add_to_highscore(plugin_memory.current_playing_players.get((int)player_playing_idx).map_idx, end_time, event.getPlayer().getDisplayName());
                        Bukkit.broadcastMessage((String)(event.getPlayer().getDisplayName() + " ended map: \u00a7b" + plugin_memory.maps.get((int)map_idx).map_name + "\u00a7r in time: \u00a7a" + df.format((double)end_time / 1000.0) + "\u00a7r"));
                        elytra_movement.player_end(player_playing_idx, "\u00a7aYay you completed the map! GZ\u00a7r");
                        event.getPlayer().sendMessage("Highscores for this map:");
                        for (int i = 0; i < plugin_memory.maps.get((int)map_idx).highscore.size(); ++i) {
                            event.getPlayer().sendMessage("" + (i + 1) + ". " + df.format((double)plugin_memory.maps.get((int)map_idx).highscore.get((int)i).time / 1000.0) + " " + plugin_memory.maps.get((int)map_idx).highscore.get((int)i).name);
                        }
                    }
                }
                return;
            }
        }
    }

    @EventHandler
    public void onPlayerDisconnect(PlayerQuitEvent event) {
        int player_idx = plugin_memory.player_playing(event.getPlayer());
        if (player_idx != -1) {
            plugin_memory.current_playing_players.get((int)player_idx).restart = false;
            elytra_movement.player_end(player_idx, "Disconnect!");
        }
    }

    @EventHandler
    public void onPlayerDrop(PlayerDropItemEvent event) {
        int player_idx = plugin_memory.player_playing(event.getPlayer());
        if (player_idx != -1) {
            event.setCancelled(true);
        }
    }

    public static void player_end(int idx, String message) {
        plugin_memory.current_playing_players.get((int)idx).player.setVelocity(plugin_memory.current_playing_players.get((int)idx).player.getVelocity().multiply(0));
        if (plugin_memory.current_playing_players.get((int)idx).restart) {
            plugin_memory.current_playing_players.get((int)idx).player.sendMessage(message);
            if (plugin_memory.current_playing_players.get((int)idx).mm.size() == 0) {
                plugin_memory.current_playing_players.get((int)idx).player.sendMessage("\u00a7bRESTARTING!\u00a7r Type \u00a7a\"/elytra stop\"\u00a7r to stop restarting.");
            }
            plugin_memory.current_playing_players.get((int)idx).current_checkpoint = 0;
            plugin_memory.current_playing_players.get((int)idx).started = false;
            plugin_memory.current_playing_players.get((int)idx).join_time = System.currentTimeMillis();
            plugin_memory.current_playing_players.get((int)idx).player.teleport(plugin_memory.maps.get((int)plugin_memory.current_playing_players.get((int)idx).map_idx).start);
        } else {
            int i;
            Location to_port_to = plugin_memory.current_playing_players.get((int)idx).start_pos;
            to_port_to.setY(to_port_to.getY() + 0.1);
            plugin_memory.current_playing_players.get((int)idx).player.setFireTicks(0);
            plugin_memory.current_playing_players.get((int)idx).player.teleport(to_port_to);
            plugin_memory.current_playing_players.get((int)idx).player.setGameMode(plugin_memory.current_playing_players.get((int)idx).gm);
            if (plugin_memory.current_playing_players.get((int)idx).gm == GameMode.CREATIVE) {
                plugin_memory.current_playing_players.get((int)idx).player.setAllowFlight(true);
            }
            plugin_memory.current_playing_players.get((int)idx).player.sendMessage(message);
            plugin_memory.current_playing_players.get((int)idx).player.getInventory().clear();
            for (i = 0; i < plugin_memory.current_playing_players.get((int)idx).player.getInventory().getSize(); ++i) {
                try {
                    plugin_memory.current_playing_players.get((int)idx).player.getInventory().setItem(i, plugin_memory.current_playing_players.get((int)idx).inv[i]);
                    continue;
                }
                catch (Exception e) {
                    System.out.println("Inventory out of bounds");
                }
            }
            for (i = 0; i < 4; ++i) {
                try {
                    plugin_memory.current_playing_players.get((int)idx).player.getInventory().setItem(36 + i, plugin_memory.current_playing_players.get((int)idx).armor[i]);
                    continue;
                }
                catch (Exception e) {
                    System.out.println("Armor out of bounds");
                }
            }
            plugin_memory.current_playing_players.get((int)idx).player.updateInventory();
            plugin_memory.current_playing_players.remove(idx);
        }
    }
}
</pre>