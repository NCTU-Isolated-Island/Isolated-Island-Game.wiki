SystemManager //單例 提供遊戲系統本身的操作  
*	OperationManager //提供發送系統請求  
	*	FetchDataResolver //提供擷取系統資料請求  
		*	void FetchAllVessels() //取得所有上線的船  

***

UserManager //單例 提供取得使用者物件  
*	User //使用者 玩家資料的最上層存取點  
	*	Player //玩家類別  
		*	Inventory //玩家的物品欄  
			*	ItemInfos //物品欄中的所有物品資訊  
			*	OnItemInfoChange -event void (InventoryItemInfo info, DataChangeType changeType) //當物品欄內容更新時的回調事件  
		*	Vessel //玩家的船  
			*	Decorations //船上的所有裝飾物  
			*	OnDecorationChange -event void (int vesselID, Decoration decoration, DataChangeType changeType) //當船上的裝飾物更新時的回調事件  
			*	OnVesselTransformUpdated -event void (int vesselID, float locationX, float locationY, float rotationEulerAngleX, float rotationEulerAngleY, float rotationEulerAngleZ) //當船的位置更新時的回調事件  
			*	OnVesselFullDataUpdated -event void (Vessel vessel) //當船的完整資料補完時的回調事件`
		*	OperationManager //提供發送玩家請求  
			*	void CreateCharacter(string nickname, string signature, GroupType groupType) //發送創建角色請求  
			*	void DrawMaterial() //發送抽素材請求  
			*	void UpdateVesselTransform(float locationX, float locationZ, float rotationEulerAngleX, float rotationEulerAngleY, float rotationEulerAngleZ) //更新船的位置資訊  
			*	void AddDecorationToVessel(int materialItemID, float positionX, float positionY, float positionZ, float rotationEulerAngleX, float rotationEulerAngleY, float rotationEulerAngleZ) //給船加上素材變成裝飾  
			*	void RemoveDecorationFromVessel(int decorationID) //移除船上裝飾  
			*	void UpdateDecorationOnVessel(int decorationID, float positionX, float positionY, float positionZ, float rotationEulerAngleX, float rotationEulerAngleY, float rotationEulerAngleZ) //更新船上裝飾的位置資訊  
		*	OnCreateCharacter -event void (Player player) //當玩家創建角色成功時的回調事件  
		*	OnDrawMaterial -event void (Item item, int count) //當玩家抽取素材成功時的回調事件  
		*	OnBindInventory -event void (Inventory inventory) //當玩家的物品欄被組裝到玩家上時的回調事件  
		*	OnBindVessel -event void (Vessel vessel) //當玩家的船被組裝到玩家上時的回調事件  
	*	OperationManager //提供發送使用者請求  
		*	void Login(ulong facebookID, string accessToken) //發送登入請求  
	*	OnPlayerOnline -event void (Player player) //當玩家上線時的回調事件  
	*	OnPlayerOffline -event void (Player player) //當玩家下線時的回調事件  

***

VesselManager //單例 儲存所有在線的船物件  
*	Vessels //所有的船  
*	OnVesselChange -event void (Vessel vessel, DataChangeType changeType) //當船物件有變化時的回調事件  
*	OnVesselTransformUpdated -event void (int vesselID, float locationX, float locationY, float rotationEulerAngleX, float rotationEulerAngleY, float rotationEulerAngleZ) //當船物件的位置有變化時的回調事件  
*	OnVesselDecorationChange -event void (int vesselID, Decoration decoration, DataChangeType changeType) //當船物件上的裝飾有變化時的回調事件  