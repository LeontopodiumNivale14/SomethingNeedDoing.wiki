ActionCommands
Void LeaveDuty()
```lua

```
Void TeleportToGCTown (Boolean useTickets = False) 
```lua
```
Single GetRecastTimeElapsed (UInt32 actionId) 
```lua
```
Single GetRealRecastTimeElapsed (UInt32 actionId) 
```lua
```
Single GetRecastTime(UInt32 actionId)
```lua
```
Single GetRealRecastTime (UInt32 actionId) 
```lua
```
Single GetSpellCooldown (UInt32 actionId) 
```lua
```
Single GetRealSpellCooldown (UInt32 actionId) 
```lua
```
Int32 GetSpellCooldownInt(UInt32 actionId)
```lua
```
Int32 GetActionStackCount(Int32 maxStacks, UInt32 actionId) 
```lua
```
Void ExecuteAction (UInt32 actionID)
```lua
```
Void ExecuteGeneralAction (UInt32 actionID)
```lua
```


AddonCommands
Void OpenRouletteDuty (Byte contentRouletteID) 
```lua
```
Void OpenRegularDuty (UInt32 cfcID) 
```lua
```
Void SelectDuty (UInt32 dutyCode) 
```lua
```
Void SetDFLanguageJ (Boolean state) 
```lua
```
Void SetDFLanguageE (Boolean state) 
```lua
```
Void SetDFLanguageD (Boolean state) 
```lua
```
Void SetDFLanguageF (Boolean state) 
```lua
```
Void SetDF JoinInProgress (Boolean state) 
```lua
```
Void SetDFUnrestricted (Boolean state) 
```lua
```
Void SetDFLevelSync (Boolean state) 
```lua
```
Void SetDFMinILvl (Boolean state) 
```lua
```
Void SetDFSilenceEcho (Boolean state) 
```lua
```
Void SetDFExplorer Mode (Boolean state) 
```lua
```
Void SetDFLimitedLeveling (Boolean state) 
```lua
```
Int32 GetDiademAetherGaugeBarCount() 
```lua
```
Int32 GetDDPassageProgress()
```lua
```
Boolean IsAddonVisible(String addonName)
```lua
```
Boolean IsNodeVisible(String addonName, Int32[] ids)
```lua
```
Boolean IsAddonReady(String addonName)
```lua
```
String GetToastNodeText(Int32 index, Int32[] nodeNumbers) 
```lua
```
String GetNodeText(String addonName, Int32[] nodeNumbers) 
```lua
```
Void SetNodeText(String addonName, String text, Int32[] ids) 
```lua
```
String GetSelectStringText(Int32 index)
```lua
```
String GetSelectIconStringText (Int32 index) 
```lua
```
Int32 GetNodeListCount(String addonName)
```lua
```

CharacterStateCommands
Boolean IsPlayerAvailable()
```lua
```
Boolean HasStatus(String statusName)
```lua
```
Boolean HasStatusId(UInt32[] statusIDs)
```lua
```
UInt32 GetStatusStackCount (UInt32 statusID)
```lua
```
Single GetStatusTimeRemaining (UInt32 statusID)
```lua
```
UInt32 GetStatusSourceID (UInt32 statusID)
```lua
```
Boolean GetCharacterCondition (Int32 flagID, Boolean hasCondition = True) 
```lua
```
String GetCharacter Name (Boolean include World = False)
```lua
```
Boolean IsInZone (Int32 zoneID)
```lua
```
Boolean IsLocalPlayerNull()
```lua
```
Boolean IsPlayerDead()
```lua
```
Boolean IsPlayerCasting() 
```lua
```
Boolean IsMoving()
```lua
```
Boolean IsPlayerOccupied() 
```lua
```
UInt32 GetGil()
```lua
```
UInt32 GetClassJobId()
```lua
```
UInt32 GetHP()
```lua
```
UInt32 GetMaxHP()
```lua
```
UInt32 GetMP()
```lua
```
UInt32 GetMaxMP()
```lua
```
Single GetPlayer RawXPos(String character = )
```lua
```
Single GetPlayer RawYPos (String character = ) 
```lua
```
Single GetPlayer RawZPos(String character = ) 
```lua
```
Int32 GetLevel(Int32 expArrayIndex = -1) 
```lua
```
Byte GetPlayerGC () 
```lua
```
Int32 GetFCRank()
```lua
```
String GetFCGrandCompany() 
```lua
```
Int32 GetFCOnlineMembers()
```lua
```
Int32 GetFCTotalMembers()
```lua
```
Void RequestAchievement Progress (UInt32 id) 
```lua
```
UInt32 GetRequestedAchievementProgress() 
```lua
```
Boolean IsAchievementComplete (Int32 id) 
```lua
```
UInt32 GetCurrentBait()
```lua
```
UInt16 GetLimitBreakCurrentValue()
```lua
```
UInt32 GetLimitBreakBarValue()
```lua
```
Byte GetLimitBreakBarCount()
```lua
```
UInt32 GetPenaltyRemainingInMinutes()
```lua
```
Byte GetMaelstromGCRank()
```lua
```
Byte GetFlamesGCRank()
```lua
```
Byte GetAddersGCRank()
```lua
```
Void SetMaelstromGCRank (Byte rank)
```lua
```
Void SetFlamesGCRank (Byte rank)
```lua
```
Void SetAddersGCRank (Byte rank)
```lua
```
Boolean HasFlightUnlocked (UInt32 territory = 0)
```lua
```

CraftingCommands 
Boolean IsCrafting() 
```lua
```
Boolean IsNotCrafting()
```lua
```
Boolean IsCollectable()
```lua
```
String GetCondition (Boolean lower = True)
```lua
```
Boolean HasCondition(String condition, Boolean lower = True)
```lua
```
Int32 GetProgress()
```lua
```
Int32 GetMaxProgress() 
```lua
```
Boolean HasMaxProgress() 
```lua
```
Int32 GetQuality() 
```lua
```
Int32 GetMaxQuality() 
```lua
```
Boolean HasMaxQuality() 
```lua
```
Int32 GetDurability() 
```lua
```
Int32 GetMaxDurability() 
```lua
```
Int32 GetCp()
```lua
```
Int32 GetMaxCp() 
```lua
```
Int32 GetGp() 
```lua
```
Int32 GetMaxGp()
```lua
```
Int32 GetStep()
```lua
```
Int32 GetPercentHQ()
```lua
```
Boolean Needs Repair (Single below = 0)
```lua
```
Boolean CanExtractMateria(Single within = 100)
```lua
```
Boolean HasStats(UInt32 craftsmanship, UInt32 control, UInt32 cp)
```lua
```
UInt32 GetProgressIncrease (UInt32 actionID)
```lua
```
UInt32 GetQualityIncrease (UInt32 actionID)
```lua
```

EntityStateCommands
Single GetDistanceToPoint (Single x, Single y, Single z) 
```lua
```
String GetTargetName()
```lua
```
Single GetTargetRawXPos()
```lua
```
Single GetTargetRawYPos()
```lua
```
Single GetTargetRawZPos() 
```lua
```
Boolean IsTargetCasting() 
```lua
```
UInt32 GetTargetActionID() 
```lua
```
UInt32 GetTargetUsedActionID() 
```lua
```
Single GetTargetHP() 
```lua
```
Single GetTargetMaxHP()
```lua
```
Single GetTargetHPP()
```lua
```
Single GetTargetRotation() 
```lua
```
Nullable 1 GetTargetObjectKind()
```lua
```
Nullable`1 GetTargetSubKind()
```lua
```
Void TargetClosestEnemy (Single distance = 0)
```lua
```
Void ClearTarget()
```lua
```
Single GetDistanceToTarget()
```lua
```
Boolean TargetHasStatus (UInt32 statusID)
```lua
```
UInt32 GetTargetFateID()
```lua
```
Boolean IsTargetMounted()
```lua
```
Boolean IsTargetInCombat() 
```lua
```
Byte GetTargetHuntRank() 
```lua
```
Single GetTargetHitboxRadius() 
```lua
```
Boolean HasTarget()
```lua
```
String GetFocusTargetName() 
```lua
```
Single GetFocusTargetRawXPos() 
```lua
```
Single GetFocusTargetRawYPos() 
```lua
```
Single GetFocusTargetRawZPos() 
```lua
```
Boolean IsFocusTargetCasting() 
```lua
```
UInt32 GetFocusTargetActionID() 
```lua
```
UInt32 GetFocusTargetUsedActionID()
```lua
```
Single GetFocusTargetHP()
```lua
```
Single GetFocusTargetMaxHP()
```lua
```
Single GetFocusTargetHPP()
```lua
```
Single GetFocusTargetRotation()
```lua
```
Void ClearFocusTarget()
```lua
```
Single GetDistanceToFocusTarget()
```lua
```
Boolean FocusTargetHasStatus (UInt32 statusID)
```lua
```
UInt32 GetFocusTargetFateID()
```lua
```
Single GetObjectRawXPos(String name)
```lua
```
Single GetObjectRawYPos(String name) 
```lua
```
Single GetObjectRawZPos(String name) 
```lua
```
Single GetDistanceToObject(String name) 
```lua
```
Boolean IsObjectCasting(String name) 
```lua
```
UInt32 GetObjectActionID (String name)
```lua
```
UInt32 GetObjectUsedActionID(String name) 
```lua
```
Single GetObjectHP (String name)
```lua
```
Single GetObjectMaxHP (String name)
```lua
```
Single GetObjectHPP (String name)
```lua
```
Single GetObjectRotation (String name)
```lua
```
Boolean ObjectHasStatus (String name, UInt32 statusID) 
```lua
```
UInt32 GetObjectFateID (String name) 
```lua
```
Boolean DoesObjectExist(String name) 
```lua
```
Boolean IsObjectMounted(String name) 
```lua
```
UInt32 GetObjectDataID (String name) 
```lua
```
Boolean IsObjectInCombat (String name) 
```lua
```
Byte GetObjectHuntRank(String name) 
```lua
```
Single GetObjectHitboxRadius(String name) 
```lua
```
String GetPartyMemberName (Int32 index) 
```lua
```
Single GetPartyMember RawXPos(Int32 index) 
```lua
```
Single GetPartyMember RawYPos (Int32 index) 
```lua
```
Single GetPartyMember RawZPos (Int32 index) 
```lua
```
Single GetDistanceToPartyMember(Int32 index) 
```lua
```
Boolean IsPartyMemberCasting(Int32 index) 
```lua
```
UInt32 GetPartyMemberActionID(Int32 index)
```lua
```
UInt32 GetPartyMember UsedActionID (Int32 index)
```lua
```
Single GetPartyMember HP (Int32 index)
```lua
```
Single GetPartyMemberMaxHP (Int32 index)
```lua
```
Single GetPartyMemberHPP (Int32 index)
```lua
```
Single GetPartyMember Rotation (Int32 index)
```lua
```
Boolean PartyMemberHasStatus (Int32 index, UInt32 statusID) 
```lua
```
Boolean IsPartyMemberMounted (Int32 index)
```lua
```
Boolean IsPartyMember InCombat (Int32 index) 
```lua
```
Single GetBuddy TimeRemaining()
```lua
```

IpcCommands

Nullable’1 PandoraGetFeatureEnabled(String feature)
```lua
```
Nullable’1 PandoraGetFeatureConfigEnabled(String feature, String config)
```lua
```
Void PandoraSetFeatureState(String feature, Boolean state)
```lua
```
Void PandoraSetFeatureConfigState(String feature, String config, Boolean state)
```lua
```
Void PandoraPauseFeature(String feature, Int32 ms)
```lua
```
Void SetAutoHookState(Boolean state)
```lua
```
Void SetAutoHookAutoGigState(Boolean state)
```lua
```
Void SetAutoHookAutoGigSize(Int32 size)
```lua
```
Void SetAutoHookAutoGigSpeed(Int32 speed)
```lua
```
Void SetAutoHookPreset (String preset)
```lua
```
Void UseAutoHookAnonymousPreset(String preset)
```lua
```
Void DeletedSelectedAutoHookPreset()
```lua
```
Void DeleteAl1AutoHookAnonymousPresets()
```lua
```
Boolean DeliveroolsTurnInRunning()
```lua
```
Boolean IsVislandRouteRunning()
```lua
```
Boolean NavIsReady()
```lua
```
Single NavBuildProgress()
```lua
```
Void NavReload()
```lua
```
Void NavRebuild()
```lua
```
Void NavPathfind(Single x, Single y, Single z, Boolean fly = False)
```lua
```
Boolean NavIsAutoLoad()
```lua
```
Void NavSetAutoLoad(Boolean state)
```lua
```
Nullable’1 QueryMeshNearestPointX(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)
```lua
```
Nullable’1 QueryMeshNearestPointY(Single x, Single y, Single z, Single halfExtentXZ, Single halfExtentY)
```lua
```
Nullable’1 QueryMeshNearestPointZ(Single x, Single y, Single z, Single half€xtentXZ, Single halfExtentY)
```lua
```
Nullable’1 QueryMeshPointOnFloorX(Single x, Single y, Single z, Boolean allowUnlandable, Single halfExtentXZ)
```lua
```
Nullable’1 QueryMeshPointOnFloorY(Single x, Single y, Single z, Boolean allowUnlandable, Single halfExtentXZ)
```lua
```
Nullable’1 QueryMeshPointOnFloorZ(Single x, Single y, Single z, Boolean allowUnlandable, Single halfExtentXZ)
```lua
```
Void PathMoveTo(Single x, Single y, Single z, Boolean fly = False)
```lua
```
Void PathStop()
```lua
```
Boolean PathIsRunning()
```lua
```
Int32 PathNumWaypoints()
```lua
```
Boolean PathGetMovementAllowed()
```lua
```
Void PathSetMovementAllowed(Boolean state)
```lua
```
Boolean PathGetAlignCamera()
```lua
```
Void PathSetAlignCamera(Boolean state)
```lua
```
Single PathGetTolerance()
```lua
```
Void PathSetTolerance(Single t)
```lua
```
Void PathfindAndMoveTo(Single x, Single y, Single z, Boolean fly = False)
```lua
```
Boolean PathfindInProgress()
```lua
```
Void ARSetSuppressed(Boolean state)
```lua
```
List’1 ARGetRegisteredCharacters()
```lua
```
List’1 ARGetRegisteredEnabledCharacters()
```lua
```
List’1 ARGetRegisteredRetainers()
```lua
```
List’1 ARGetRegisteredEnabledRetainers()
```lua
```
Boolean ARAnyWaitingToBeProcessed(Boolean allCharacters = False)
```lua
```
Boolean ARRetainersWaitingToBeProcessed(Boolean allCharacters = False)
```lua
```
Boolean ARSubsWaitingToBeProcessed(Boolean allCharacters = False)
```lua
```
Void PauseYesAlready()
```lua
```
Void RestoreYesAlready()
```lua
```

Quest Commands,
Boolean IsQuestAccepted(UInt16 id)
```lua
```
Boolean IsQuestComplete(UInt16 id)
```lua
```
Byte GetQuestSequence(UInt16 id)
```lua
```
Nullable*1 GetQuestIDByName(String name)
```lua
```

```lua
```
SystemConmands
```lua
```
String GetClipboard()
```lua
```
Void SetClipboard(string text)
```lua
```
Void CrashTheGame()
```lua
```
Void LogInfo(Object text)
```lua
```
Void LogDebug(Object text)
```lua
```
Void LogVerbose(Object text)
```lua
```
Boolean HasPlugin(String name)
```lua
```

WorldStateCommands

Int32 GetZone1D()
```lua
```
Single GetFlagxCoord()
```lua
```
Single GetFlag¥Coord()
```lua
```
Single GetFlagZone()
```lua
```
Void SetMapFlag(UInt32 territory, Single worldX, Single worldZ)
```lua
```
Byte GetActiveWeather1D()
```lua
```
Int64 GetCurrentEorzeaTimestamp()
```lua
```
Int32 GetCurrentEorzeaSecond()
```lua
```
Int32 GetCurrentEorzeaMinute()
```lua
```
Int32 GetCurrentEorzeaHour()
```lua
```
List’1 GetActiveFates()
```lua
```
UInt16 GetNearestFate()
```lua
```
Boolean IsInFate()
```lua
```
Single GetFateDuration(UInt16 fateID)
```lua
```
Single GetFateHandInCount(UInt16 fateID)
```lua
```
Single GetFateLocationX(UInt16 fateID)
```lua
```
Single GetFateLocationY(UInt16 fateID)
```lua
```
Single GetFateLocationZ(UInt16 fateID)
```lua
```
Single GetFateProgress(UInt16 fateID)
```lua
```
Single GetContentTimeLeft()
```lua
```
UInt32 GetCurrentOceanFishingRoute()
```lua
```
Byte GetCurrentOceanFishingTimeOfDay()
```lua
```
Int32 GetCurrentOceanFishingStatus()
```lua
```
Byte GetCurrentOceanFishingZone()
```lua
```
Single GetCurrentOceanFishingZoneTimeLeft()
```lua
```
Ulnt32 GetCurrentOceanFishingTimeOffset()
```lua
```
UInt32 GetCurrentOceanFishingWeather1D()
```lua
```
Boolean OceanFishingIsSpectralActive()
```lua
```
UInt32 GetCurrentOceanFishingMission1Type()
```lua
```
UInt32 GetCurrentOceanFishingMission2Type()
```lua
```
UInt32 GetCurrentOceanFishingMission3Type()
```lua
```
Byte GetCurrentOceanFishingMission1Goal()
```lua
```
Byte GetCurrentOceanFishingMission2Goal()
```lua
```
Byte GetCurrentOceanFishingMission3Goal()
```lua
```
String GetCurrentOceanFishingMission1Name()
```lua
```
String GetCurrentOceanFishingMission2Name()
```lua
```
String GetCurrentOceanFishingMission3Name()
```lua
```
Ulnt32 GetCurrentOceanFishingMission1Progress()
```lua
```
UInt32 GetCurrentOceanFishingMission2Progress()
```lua
```
UInt32 GetCurrentOceanFishingMission3Progress()
```lua
```
UInt32 GetCurrentOceanFishingPoints()
```lua
```
UInt32 GetCurrentOceanFishingScore()
```lua
```
UInt32 GetCurrentOceanFishingTotalScore()
```lua
```
Single GetAccursedHoardRawXx()
```lua
```
Single GetAccursedHoardRawY()
```lua
```
Single GetAccursedHoardRawZ()
```lua
```
List’1 GetBronzeChestLocations()
```lua
```
List’1 GetSilverChestLocations()
```lua
```
List’1 GetGoldChestLocations()
```lua
```
List’1 GetMimicChestLocations()
```lua
```
ValueTuple*3 GetPassageLocation()
```lua
```
List’1 GetTrapLocations()
```lua
```
List'1 GetNearbyObjectNames(Single distance = 0, Byte objectKind = 0)
```lua
```
