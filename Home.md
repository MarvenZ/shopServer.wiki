# Server Classes

## Server
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

## Customer
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| nUserId | int | | null | true | |
| UserGeoInfo | GeoInfo | | null | true | |


## Order
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| nUserId | int | | null | true | Identify who made the order |
| OrderGeoInfo | GeoInfo | | null | true | where to deliver |
| mOrderItems | map< int nItmenId, int nItemNum > | 1024 | null | true | |
| cOrderStatus | 

## Item


# Server Functions

## getStockInfo( )

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| no params to send |
### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| arrItemListsOfMultipleWarehouses[][] | int array[][] | [5][1024] | [][] | true | the item lists of all warehouse, then full this.warehouses|

## makeMenu( User * User.UserGeoInfo , this.warehouses )
make a menu according to user's GeoInfo
### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| UserGeoInfo | GeoInfo * | | null | user's GeoInfo |
### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| arrMenu | int array[] | int arr[1024] | [0] | true | generated menu, to be send |


## sendMenu( User * User.UserId , int arrMenu[] )
set user the menu
### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| arrMenu | int array[] | int arr[1024] | [0] | true | generated menu, to be send |

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| response | int | 1 | -1 | true | judge success or not |


## userMakeOrder( int nUserId, map<int,int>  mItemList[] )
### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| mItemList | map<int,int> | map<int,int>[1024} | [0] | true | items user want to buy |

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
|no response |


## checkStock( User * userItemList, this.stockInfo )

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| userItemList | map<int,int> | map<int,int>[1024} | [0] | true | items user want to buy |
| arrMenu | int array[] | int arr[1024] | [0] | true | generated menu, to be send |

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| cannotBuyList | int array[] | int arr[1024] | [0] | true | generated cannot buy list  |
empty array means user can buy all the items he wants

## userConfirmAndPayOrder( int nUserId, map<int,int>  mItemList[], Pay nPayId )

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| mItemList | map<int,int> | map<int,int>[1024} | [0] | true | items user want to buy |
| nPayId | int | | 0 | true | check whether money is recieved |

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|
| response | int | 1 | -1 | true | judge success or not |


## API name

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|



## API name

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|



## API name

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|



## API name

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|



## API name

### request
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|

### response
| para_name | param_type | max_lenth | default_value |compusary | param_description |
|:---:|:---:|:---:|:---:|:---:|:---|



