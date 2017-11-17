Policy rules format is XML:

\<rules\>  
    \<rule ruleNumber="_n_"\>  
        \<federate\>_federate name_\</federate\>  
        \<entity\>_entity ID _\</entity\>  
        \<objectName\>_object class name_\</objectName\>  
        \<attribute\>_attribute name_\</attribute\>  
    \</rule\>  
\</rules\>  

Note that \<objectName\> is overloaded to be either object class name or entity class name.

Examples:

\<rules\>  
    \<rule ruleNumber="1"\>  
       \<federate\>CGF\</federate\>  
        \<entity\>*\</entity\>  
        \<objectName\>HLArootObject.BaseEntity.PhysicalEntity.Aircraft\</objectName\>  
        \<attribute\>PowerOn\</attribute\>  
    \</rule\>  
    \<rule ruleNumber="2"\>  
        \<federate\>CGF\</federate\>  
        \<entity\>*\</entity\>  
        \<objectName\>HLArootObject.BaseEntity.PhysicalEntity.Aircraft\</objectName\>  
        \<attribute\>Marking\</attribute\>  
    \</rule\>  
    \<rule ruleNumber="3"\>  
        \<federate\>CGF\</federate\>  
        \<entity\>*\</entity\>  
        \<objectName\>HLAinteractionRoot.Detonation\</objectName\>  
        \<attribute\>*\</attribute\>  
    \</rule\>  
\</rules\>  
