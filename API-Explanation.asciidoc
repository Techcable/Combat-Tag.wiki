basic code to use the api
<<code java>>
                CombatTagApi combatApi;
		if(getServer().getPluginManager().getPlugin("CombatTag") != null){
			combatApi = new CombatTagApi((CombatTag)getServer().getPluginManager().getPlugin("CombatTag")); 
		}
<</code>>

Available methods:
<<code java>>
	/**
	 * Checks to see if the player is in combat. The combat time can be configured by the server owner
	 * If the player has died while in combat the player is no longer considered in combat and as such will return false
	 * @param playerName
	 * @return true if player is in combat
	 */
	public boolean isInCombat(String name)
	
	/**
	 * Returns the time before the tag is over
	 *  -1 if the tag has expired
	 * @param name
	 */
	public long getRemainingTagTime(String name)
	
	/**
	 * Returns if the entity is an NPC
	 * @param entity
	 * @return true if the player is an NPC
	 */
	public boolean isNPC(Entity entity)
	
	/**
	 * Tags player
	 * @param player
	 * @return true if the action is successful, false if not
	 */
	public boolean tagPlayer(Player player)
	
	
	/**
	 * Untags player
	 * @param player
	 * @return nothing
	 */
	public void untagPlayer(Player player)

	/**
	 * Returns the value of a configuration option with the specified name
	 * @param Name of config option
	 * @return String value of option
	 */
	public String getConfigOption(String configKey)
<</code>>