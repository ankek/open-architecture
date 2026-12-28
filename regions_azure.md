variable "regions_azure" {
  type = map(object({
    code  = string
    tag   = string
    label = string 
    description = string
  }))
  description = "The location where the resource or supported workload exists according to regions in Azure Cloud providers"
  default = {
    germany_west_central = { code : "gwc", tag : "germanywestcentral", label : "", description : "Azure Germany West Central" },
    north_europe         = { code : "neu", tag : "northeurope", label : "", description : "Azure North Europe" },
    sweden_central       = { code : "swc", tag : "swedencentral", label : "", description : "Azure Sweden Central" },
    switzerland_north    = { code : "swn", tag : "switzerland-north", label : "", description : "Azure Switzerland North" },
    west_europe          = { code : "weu", tag : "westeurope", label : "", description : "Azure West Europe" },
  }
}
