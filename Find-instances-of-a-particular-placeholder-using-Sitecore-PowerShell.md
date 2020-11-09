    $db = "master:"
    $rootItemPath = "RootItemPath"#To be updated
	$placeholderName = "main" #To be updated
	$langList = "en", "ar-AE";#To be updated
    
    
    $rootItemPathWithDB = $db+$rootItemPath
    $rootItem = Get-Item -Path $rootItemPathWithDB
    $out = new-object psobject
    
    $table = New-Object System.Data.DataTable
    $col1 = New-Object System.Data.DataColumn ItemPath
    $col2 = New-Object System.Data.DataColumn Language
    $col3 = New-Object System.Data.DataColumn Rendering
    $table.Columns.Add($col1)
    $table.Columns.Add($col2)
    $table.Columns.Add($col3)
    
                
    function WriteToTable($renderingInstance)
    {
            $RenderingWithIssue = Get-Item -Path $db -ID $renderingInstance.ItemID
            $row = $table.NewRow()
            $row.ItemPath = $renderingInstance.OwnerItemPath
            $row.Language = $lang.ToString()
           $row.Rendering = $RenderingWithIssue.Name
            $table.Rows.Add($row)
    }
                
    function GetItemsWithMainPlaceHolder($rootItemPath )
    {
      foreach($lang in $langList)
      {
        $renderingInstances = $rootItem | Get-Rendering -Placeholder $placeholderName -FinalLayout
        if($renderingInstances)
        {
         foreach($renderingInstance in $renderingInstances)
         {
          if($renderingInstance)
          {
             WriteToTable($renderingInstance)
          }
         }
       }
  
       foreach ( $item in Get-ChildItem -Item $rootItem  -Recurse )
       {
        $renderingInstances = $item  | Get-Rendering -Placeholder $placeholderName -FinalLayout
       if($renderingInstances)
       {
         foreach($renderingInstance in $renderingInstances)
         {
          if($renderingInstance)
          {
            WriteToTable($renderingInstance)
           }
        }
     }
     }
     }
     }
     
     GetItemsWithMainPlaceHolder($rootItemPath)
     write-output $table
