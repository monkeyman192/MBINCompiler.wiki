See also:  
- [MBIN Format](MBIN-Format)  
- [MBIN Header Format v0 (Vanilla)](MBIN-Header-Format-v0)  
- [MBIN Header Format v1 (MBINCompiler)](MBIN-Header-Format-v1)  
  

| Offset | Size   | Type      | Name
|--------|--------|-----------|--------------
| 0x0000 | 0x0004 | uint32    | [MagicID](#magicid)
| 0x0004 | 0x0004 | uint32    | [FormatID](#formatid)
| 0x0008 | 0x0004 | uint32    | [VersionID](#versionid)
| 0x0010 | 0x0008 | uint64    | [TemplateGUID](#templateguid)
| 0x0018 | 0x0040 | char[64]  | [TemplateName](#templatename)
| 0x0058 | 0x0008 | uint64    | [MetaOffset](#metaoffset)

## Fields  

**<a name="magicid">MagicID</a>** ([Vanilla](MBIN-Header-Format-v0#magicid))

**<a name="formatid">FormatID</a>**:  
The low short is [FormatNMS](#formatnms).  
The high short is [FormatAPI](#formatapi).  

**<a name="versionid">VersionID</a>**:  
The low word is [VersionNMS](#versionnms).  
The high word is [VersionAPI](#versionapi).  

**<a name="templateguid">TemplateGUID</a>** ([Vanilla](MBIN-Header-Format-v0#templateguid))  
**<a name="templatename">TemplateName</a>** ([Vanilla](MBIN-Header-Format-v0#templatename))  

**<a name="metaoffset">MetaOffset</a>**:  
This will have the offset from the start of the file to the end of the MBIN data, where the metadata will be stored.  

## Sub-Fields  

**<a name="formatnms">FormatNMS</a>**:  
This is always 2500.  

**<a name="formatapi">FormatAPI</a>**:  
This indicates the libMBIN format version.  
For header format v0 and v1 this will be 0.  
For header format v2+ this will be 2 or higher.  

**<a name="versionnms">VersionNMS</a>**:  
4 bytes. Each byte stores the value of the corresponding version component:  
- Major.Minor.0.0  
_Only the major and minor components are used for NMS versions._  

**<a name="versionapi">VersionAPI</a>**:  
4 bytes. Each byte stores the value of the corresponding version component:  
- Major.Minor.Release.Prerelease  