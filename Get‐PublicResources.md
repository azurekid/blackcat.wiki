module: BlackCat

Retrieves public resources based on a name

## SYNTAX

```powershell
Get-AzPublicResources
    [-Name] <string>
    [-Type <string>]
    [-WordList <string>]
    [-ThrottleLimit <int>]
    [<CommonParameters>]
```

## DESCRIPTION

The Get-AzPublicResources function retrieves Azure public resources by generating DNS names based on the provided name and type, and then performing DNS resolution to check their validity.

## OVERVIEW

This script is designed to facilitate the discovery of Azure public resources. It generates possible DNS names using the provided base name and type, and performs DNS resolution to identify valid resources. The script supports parallel processing to enhance performance, especially useful when dealing with a large number of permutations.

## EXAMPLES

### Example 1: Retrieve Azure public resources for a specified name and type

```powershell
Get-AzPublicResources -Name "example" -Type "blob"
```

This command retrieves Azure public resources for the name "example" with the type "blob".

### Example Output

![image](https://github.com/user-attachments/assets/1ea586ce-477c-4e4e-84ed-f5693aa11940)

### Example 2: Retrieve Azure public resources using permutations from a word list

```powershell
Get-AzPublicResources -Name "example" -WordList "wordlist.txt"
```

This command retrieves Azure public resources for the name "example" using permutations from the specified word list.

### Example Output

```txt
Loaded 100 permutations from 'wordlist.txt'
Starting DNS resolution for 1500 names...
Get-AzPublicResources: 'exampleword1.blob.core.windows.net' is valid
Get-AzPublicResources: 'exampleword2.file.core.windows.net' does not exist
```

## PARAMETERS

#### Name

