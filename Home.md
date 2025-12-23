# R3Extends4WinForms API reference

R3Extends4WinForms is the extension methods for [System.Windows.WinForms](https://learn.microsoft.com/dotnet/api/system.windows.forms) for [R3](https://github.com/Cysharp/R3).

## [System.Windows.Forms](https://learn.microsoft.com/dotnet/api/system.windows.forms) events from `AsObservable` method

The extension methods used in R3Extends are as follows:

```csharp
/// Any event<AnyEventHandler> as Observable...
public Observable<AnyEventHandler> AnyEventAsObservable(CancellationToken tkn = default)
```

### [Application](https://learn.microsoft.com/dotnet/api/system.windows.forms.application)

Extensions implement at [ApplicationR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ApplicationR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ApplicationExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.applicationexit) | `ApplicationExitAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EnterThreadModal](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.enterthreadmodal) | `EnterThreadModalAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Idle](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.idle) | `IdleAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LeaveThreadModal](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.leavethreadmodal) | `LeaveThreadModalAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ThreadException](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.threadexception) | `ThreadExceptionAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ThreadExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.threadexit) | `ThreadExitAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ApplicationContext](https://learn.microsoft.com/dotnet/api/system.windows.forms.applicationcontext)

Extensions implement at [ApplicationContextR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ApplicationContextR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ThreadExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.applicationcontext.threadexit) | `ThreadExitAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [AutoCompleteStringCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.autocompletestringcollection)

Extensions implement at [AutoCompleteStringCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/AutoCompleteStringCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.autocompletestringcollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [BindableComponent](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindablecomponent)

Extensions implement at [BindableComponentR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindableComponentR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BindingContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindablecomponent.bindingcontextchanged) | `BindingContextChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |

### [Binding](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding)

Extensions implement at [BindingR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindingR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.bindingcomplete) | `BindingCompleteAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Format](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.format) | `FormatAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Parse](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.parse) | `ParseAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [BindingManagerBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase)

Extensions implement at [BindingManagerBaseR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindingManagerBaseR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.bindingcomplete) | `BindingCompleteAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.currentchanged) | `CurrentChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.currentitemchanged) | `CurrentItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.dataerror) | `DataErrorAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PositionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.positionchanged) | `PositionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [BindingNavigator](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingnavigator)

Extensions implement at [BindingNavigatorR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindingNavigatorR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RefreshItems](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingnavigator.refreshitems) | `RefreshItemsAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [BindingsCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection)

Extensions implement at [BindingsCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindingsCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CollectionChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection.collectionchanging) | `CollectionChangingAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [BindingSource](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource)

Extensions implement at [BindingSourceR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/BindingSourceR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AddingNew](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.addingnew) | `AddingNewAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.bindingcomplete) | `BindingCompleteAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.currentchanged) | `CurrentChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.currentitemchanged) | `CurrentItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.dataerror) | `DataErrorAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.datamemberchanged) | `DataMemberChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.datasourcechanged) | `DataSourceChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ListChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.listchanged) | `ListChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PositionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.positionchanged) | `PositionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ButtonBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase)

Extensions implement at [ButtonBaseR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ButtonBaseR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CommandCanExecuteChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandcanexecutechanged) | `CommandCanExecuteChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [CommandChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandchanged) | `CommandChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [CommandParameterChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandparameterchanged) | `CommandParameterChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |

### [CheckBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox)

Extensions implement at [CheckBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/CheckBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AppearanceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.appearancechanged) | `AppearanceChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.checkedchanged) | `CheckedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.checkstatechanged) | `CheckStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [CheckedListBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox)

Extensions implement at [CheckedListBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/CheckedListBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.itemcheck) | `ItemCheckAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.mouseclick) | `MouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ComboBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox)

Extensions implement at [ComboBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ComboBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.drawitem) | `DrawItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdown) | `DropDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdownclosed) | `DropDownClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdownstylechanged) | `DropDownStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MeasureItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.measureitem) | `MeasureItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.selectedindexchanged) | `SelectedIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectionChangeCommitted](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.selectionchangecommitted) | `SelectionChangeCommittedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextUpdate](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.textupdate) | `TextUpdateAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [CommonDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.commondialog)

Extensions implement at [CommonDialogR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/CommonDialogR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [HelpRequest](https://learn.microsoft.com/dotnet/api/system.windows.forms.commondialog.helprequest) | `HelpRequestAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ContextMenu](https://learn.microsoft.com/dotnet/api/system.windows.forms.contextmenu)

Extensions implement at [ContextMenuR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ContextMenuR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Collapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.contextmenu.collapse) | `CollapseAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [Popup](https://learn.microsoft.com/dotnet/api/system.windows.forms.contextmenu.popup) | `PopupAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [Control](https://learn.microsoft.com/dotnet/api/system.windows.forms.control)

Extensions implement at [ControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backcolorchanged) | `BackColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backgroundimagechanged) | `BackgroundImageChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BackgroundImageLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backgroundimagelayoutchanged) | `BackgroundImageLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BindingContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.bindingcontextchanged) | `BindingContextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CausesValidationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.causesvalidationchanged) | `CausesValidationChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ChangeUICues](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.changeuicues) | `ChangeUICuesAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ClientSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.clientsizechanged) | `ClientSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.contextmenustripchanged) | `ContextMenuStripChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ControlAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.controladded) | `ControlAddedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ControlRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.controlremoved) | `ControlRemovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CursorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.cursorchanged) | `CursorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.datacontextchanged) | `DataContextChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [DockChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dockchanged) | `DockChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.doubleclick) | `DoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DpiChangedAfterParent](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dpichangedafterparent) | `DpiChangedAfterParentAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DpiChangedBeforeParent](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dpichangedbeforeparent) | `DpiChangedBeforeParentAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragDrop](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragdrop) | `DragDropAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragenter) | `DragEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragleave) | `DragLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragover) | `DragOverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.enabledchanged) | `EnabledChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Enter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.enter) | `EnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.fontchanged) | `FontChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.forecolorchanged) | `ForeColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.givefeedback) | `GiveFeedbackAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [HelpRequested](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.helprequested) | `HelpRequestedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ImeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.imemodechanged) | `ImeModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keydown) | `KeyDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keypress) | `KeyPressAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keyup) | `KeyUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Layout](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.layout) | `LayoutAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Leave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.leave) | `LeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.locationchanged) | `LocationChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MarginChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.marginchanged) | `MarginChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseCaptureChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousecapturechanged) | `MouseCaptureChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseclick) | `MouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousedoubleclick) | `MouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousedown) | `MouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseenter) | `MouseEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousehover) | `MouseHoverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseleave) | `MouseLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousemove) | `MouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseup) | `MouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Move](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.move) | `MoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PaddingChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.paddingchanged) | `PaddingChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Paint](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.paint) | `PaintAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ParentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.parentchanged) | `ParentChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.previewkeydown) | `PreviewKeyDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [QueryAccessibilityHelp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.queryaccessibilityhelp) | `QueryAccessibilityHelpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.querycontinuedrag) | `QueryContinueDragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RegionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.regionchanged) | `RegionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Resize](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.resize) | `ResizeAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.righttoleftchanged) | `RightToLeftChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.sizechanged) | `SizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [StyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.stylechanged) | `StyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SystemColorsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.systemcolorschanged) | `SystemColorsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TabIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.tabindexchanged) | `TabIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TabStopChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.tabstopchanged) | `TabStopChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.textchanged) | `TextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Validated](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.validated) | `ValidatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Validating](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.validating) | `ValidatingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [VisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.visiblechanged) | `VisibleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [CurrencyManager](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager)

Extensions implement at [CurrencyManagerR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/CurrencyManagerR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.itemchanged) | `ItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ListChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.listchanged) | `ListChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MetaDataChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.metadatachanged) | `MetaDataChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DataGrid](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid)

Extensions implement at [DataGridR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AllowNavigationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.allownavigationchanged) | `AllowNavigationChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [BackButtonClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.backbuttonclick) | `BackButtonClickAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [BackgroundColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.backgroundcolorchanged) | `BackgroundColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.borderstylechanged) | `BorderStyleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [CaptionVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.captionvisiblechanged) | `CaptionVisibleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [CurrentCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.currentcellchanged) | `CurrentCellChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.datasourcechanged) | `DataSourceChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [FlatModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.flatmodechanged) | `FlatModeChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [Navigate](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.navigate) | `NavigateAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ParentRowsLabelStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.parentrowslabelstylechanged) | `ParentRowsLabelStyleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ParentRowsVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.parentrowsvisiblechanged) | `ParentRowsVisibleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.scroll) | `ScrollAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ShowParentDetailsButtonClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagrid.showparentdetailsbuttonclick) | `ShowParentDetailsButtonClickAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [DataGridBoolColumn](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridboolcolumn)

Extensions implement at [DataGridBoolColumnR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridBoolColumnR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AllowNullChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridboolcolumn.allownullchanged) | `AllowNullChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [FalseValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridboolcolumn.falsevaluechanged) | `FalseValueChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [TrueValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridboolcolumn.truevaluechanged) | `TrueValueChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [DataGridColumnStyle](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle)

Extensions implement at [DataGridColumnStyleR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridColumnStyleR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AlignmentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.alignmentchanged) | `AlignmentChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [FontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.fontchanged) | `FontChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [HeaderTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.headertextchanged) | `HeaderTextChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [MappingNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.mappingnamechanged) | `MappingNameChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [NullTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.nulltextchanged) | `NullTextChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [WidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridcolumnstyle.widthchanged) | `WidthChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [DataGridTableStyle](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle)

Extensions implement at [DataGridTableStyleR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridTableStyleR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AllowSortingChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.allowsortingchanged) | `AllowSortingChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [AlternatingBackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.alternatingbackcolorchanged) | `AlternatingBackColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [BackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.backcolorchanged) | `BackColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ColumnHeadersVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.columnheadersvisiblechanged) | `ColumnHeadersVisibleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.forecolorchanged) | `ForeColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [GridLineColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.gridlinecolorchanged) | `GridLineColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [GridLineStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.gridlinestylechanged) | `GridLineStyleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [HeaderBackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.headerbackcolorchanged) | `HeaderBackColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [HeaderFontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.headerfontchanged) | `HeaderFontChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [HeaderForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.headerforecolorchanged) | `HeaderForeColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [LinkColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.linkcolorchanged) | `LinkColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [LinkHoverColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.linkhovercolorchanged) | `LinkHoverColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [MappingNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.mappingnamechanged) | `MappingNameChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [PreferredColumnWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.preferredcolumnwidthchanged) | `PreferredColumnWidthChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [PreferredRowHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.preferredrowheightchanged) | `PreferredRowHeightChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [RowHeadersVisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.rowheadersvisiblechanged) | `RowHeadersVisibleChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [RowHeaderWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.rowheaderwidthchanged) | `RowHeaderWidthChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [SelectionBackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.selectionbackcolorchanged) | `SelectionBackColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [SelectionForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridtablestyle.selectionforecolorchanged) | `SelectionForeColorChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [DataGridView](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview)

Extensions implement at [DataGridViewR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridViewR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AllowUserToAddRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoaddrowschanged) | `AllowUserToAddRowsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AllowUserToDeleteRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertodeleterowschanged) | `AllowUserToDeleteRowsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AllowUserToOrderColumnsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoordercolumnschanged) | `AllowUserToOrderColumnsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AllowUserToResizeColumnsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoresizecolumnschanged) | `AllowUserToResizeColumnsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AllowUserToResizeRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoresizerowschanged) | `AllowUserToResizeRowsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AlternatingRowsDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.alternatingrowsdefaultcellstylechanged) | `AlternatingRowsDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoSizeColumnModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizecolumnmodechanged) | `AutoSizeColumnModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoSizeColumnsModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizecolumnsmodechanged) | `AutoSizeColumnsModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoSizeRowsModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizerowsmodechanged) | `AutoSizeRowsModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BackgroundColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.backgroundcolorchanged) | `BackgroundColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.borderstylechanged) | `BorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CancelRowEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cancelrowedit) | `CancelRowEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellBeginEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellbeginedit) | `CellBeginEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellborderstylechanged) | `CellBorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellclick) | `CellClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellContentClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontentclick) | `CellContentClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellContentDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontentdoubleclick) | `CellContentDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontextmenustripchanged) | `CellContextMenuStripChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellContextMenuStripNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontextmenustripneeded) | `CellContextMenuStripNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celldoubleclick) | `CellDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellEndEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellendedit) | `CellEndEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellenter) | `CellEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellErrorTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellerrortextchanged) | `CellErrorTextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellErrorTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellerrortextneeded) | `CellErrorTextNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellFormatting](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellformatting) | `CellFormattingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellleave) | `CellLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseclick) | `CellMouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousedoubleclick) | `CellMouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousedown) | `CellMouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseenter) | `CellMouseEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseleave) | `CellMouseLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousemove) | `CellMouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseup) | `CellMouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellPainting](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellpainting) | `CellPaintingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellParsing](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellparsing) | `CellParsingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstatechanged) | `CellStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstylechanged) | `CellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellStyleContentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstylecontentchanged) | `CellStyleContentChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellToolTipTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celltooltiptextchanged) | `CellToolTipTextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellToolTipTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celltooltiptextneeded) | `CellToolTipTextNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellValidated](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalidated) | `CellValidatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellValidating](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalidating) | `CellValidatingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvaluechanged) | `CellValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellValueNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalueneeded) | `CellValueNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CellValuePushed](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvaluepushed) | `CellValuePushedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnadded) | `ColumnAddedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columncontextmenustripchanged) | `ColumnContextMenuStripChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnDataPropertyNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndatapropertynamechanged) | `ColumnDataPropertyNameChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndefaultcellstylechanged) | `ColumnDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnDisplayIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndisplayindexchanged) | `ColumnDisplayIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnDividerDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndividerdoubleclick) | `ColumnDividerDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnDividerWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndividerwidthchanged) | `ColumnDividerWidthChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeaderCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadercellchanged) | `ColumnHeaderCellChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeaderMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadermouseclick) | `ColumnHeaderMouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeaderMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadermousedoubleclick) | `ColumnHeaderMouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeadersBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersborderstylechanged) | `ColumnHeadersBorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeadersDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersdefaultcellstylechanged) | `ColumnHeadersDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeadersHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersheightchanged) | `ColumnHeadersHeightChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnHeadersHeightSizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersheightsizemodechanged) | `ColumnHeadersHeightSizeModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnMinimumWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnminimumwidthchanged) | `ColumnMinimumWidthChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnnamechanged) | `ColumnNameChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnremoved) | `ColumnRemovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnSortModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnsortmodechanged) | `ColumnSortModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnstatechanged) | `ColumnStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnToolTipTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columntooltiptextchanged) | `ColumnToolTipTextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnwidthchanged) | `ColumnWidthChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.currentcellchanged) | `CurrentCellChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CurrentCellDirtyStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.currentcelldirtystatechanged) | `CurrentCellDirtyStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataBindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.databindingcomplete) | `DataBindingCompleteAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.dataerror) | `DataErrorAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.datamemberchanged) | `DataMemberChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.datasourcechanged) | `DataSourceChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.defaultcellstylechanged) | `DefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DefaultValuesNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.defaultvaluesneeded) | `DefaultValuesNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EditingControlShowing](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.editingcontrolshowing) | `EditingControlShowingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EditModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.editmodechanged) | `EditModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [GridColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.gridcolorchanged) | `GridColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MultiSelectChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.multiselectchanged) | `MultiSelectChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [NewRowNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.newrowneeded) | `NewRowNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowcontextmenustripchanged) | `RowContextMenuStripChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowContextMenuStripNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowcontextmenustripneeded) | `RowContextMenuStripNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdefaultcellstylechanged) | `RowDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowDirtyStateNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdirtystateneeded) | `RowDirtyStateNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowDividerDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdividerdoubleclick) | `RowDividerDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowDividerHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdividerheightchanged) | `RowDividerHeightChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowenter) | `RowEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowErrorTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowerrortextchanged) | `RowErrorTextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowErrorTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowerrortextneeded) | `RowErrorTextNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeaderCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadercellchanged) | `RowHeaderCellChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeaderMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadermouseclick) | `RowHeaderMouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeaderMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadermousedoubleclick) | `RowHeaderMouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeadersBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadersborderstylechanged) | `RowHeadersBorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeadersDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadersdefaultcellstylechanged) | `RowHeadersDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeadersWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheaderswidthchanged) | `RowHeadersWidthChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeadersWidthSizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheaderswidthsizemodechanged) | `RowHeadersWidthSizeModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightchanged) | `RowHeightChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeightInfoNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightinfoneeded) | `RowHeightInfoNeededAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowHeightInfoPushed](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightinfopushed) | `RowHeightInfoPushedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowleave) | `RowLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowMinimumHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowminimumheightchanged) | `RowMinimumHeightChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowPostPaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowpostpaint) | `RowPostPaintAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowPrePaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowprepaint) | `RowPrePaintAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowsAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsadded) | `RowsAddedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowsDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsdefaultcellstylechanged) | `RowsDefaultCellStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowsRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsremoved) | `RowsRemovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowstatechanged) | `RowStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowUnshared](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowunshared) | `RowUnsharedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowValidated](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowvalidated) | `RowValidatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RowValidating](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowvalidating) | `RowValidatingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.scroll) | `ScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.selectionchanged) | `SelectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SortCompare](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.sortcompare) | `SortCompareAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Sorted](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.sorted) | `SortedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [UserAddedRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.useraddedrow) | `UserAddedRowAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [UserDeletedRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.userdeletedrow) | `UserDeletedRowAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [UserDeletingRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.userdeletingrow) | `UserDeletingRowAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DataGridViewCellCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcellcollection)

Extensions implement at [DataGridViewCellCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridViewCellCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcellcollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DataGridViewColumnCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcolumncollection)

Extensions implement at [DataGridViewColumnCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridViewColumnCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcolumncollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DataGridViewRowCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewrowcollection)

Extensions implement at [DataGridViewRowCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DataGridViewRowCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewrowcollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DateTimePicker](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker)

Extensions implement at [DateTimePickerR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DateTimePickerR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CloseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.closeup) | `CloseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.dropdown) | `DropDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormatChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.formatchanged) | `FormatChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.valuechanged) | `ValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [DomainUpDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.domainupdown)

Extensions implement at [DomainUpDownR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/DomainUpDownR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [SelectedItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.domainupdown.selecteditemchanged) | `SelectedItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ErrorProvider](https://learn.microsoft.com/dotnet/api/system.windows.forms.errorprovider)

Extensions implement at [ErrorProviderR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ErrorProviderR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.errorprovider.righttoleftchanged) | `RightToLeftChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [FileDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.filedialog)

Extensions implement at [FileDialogR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/FileDialogR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [FileOk](https://learn.microsoft.com/dotnet/api/system.windows.forms.filedialog.fileok) | `FileOkAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [FontDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.fontdialog)

Extensions implement at [FontDialogR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/FontDialogR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Apply](https://learn.microsoft.com/dotnet/api/system.windows.forms.fontdialog.apply) | `ApplyAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [Form](https://learn.microsoft.com/dotnet/api/system.windows.forms.form)

Extensions implement at [FormR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/FormR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Activated](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.activated) | `ActivatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoValidateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.autovalidatechanged) | `AutoValidateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Deactivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.deactivate) | `DeactivateAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.dpichanged) | `DpiChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormBorderColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formbordercolorchanged) | `FormBorderColorChangedAsObservable` | ❌ | ❌ | ❌ | ✅ |
| [FormCaptionBackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formcaptionbackcolorchanged) | `FormCaptionBackColorChangedAsObservable` | ❌ | ❌ | ❌ | ✅ |
| [FormCaptionTextColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formcaptiontextcolorchanged) | `FormCaptionTextColorChangedAsObservable` | ❌ | ❌ | ❌ | ✅ |
| [FormClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formclosed) | `FormClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormClosing](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formclosing) | `FormClosingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormCornerPreferenceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formcornerpreferencechanged) | `FormCornerPreferenceChangedAsObservable` | ❌ | ❌ | ❌ | ✅ |
| [HelpButtonClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.helpbuttonclicked) | `HelpButtonClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [InputLanguageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.inputlanguagechanged) | `InputLanguageChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [InputLanguageChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.inputlanguagechanging) | `InputLanguageChangingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.load) | `LoadAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MaximizedBoundsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.maximizedboundschanged) | `MaximizedBoundsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MaximumSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.maximumsizechanged) | `MaximumSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MdiChildActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.mdichildactivate) | `MdiChildActivateAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MinimumSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.minimumsizechanged) | `MinimumSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ResizeBegin](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.resizebegin) | `ResizeBeginAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ResizeEnd](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.resizeend) | `ResizeEndAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Shown](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.shown) | `ShownAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [GridColumnStylesCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.gridcolumnstylescollection)

Extensions implement at [GridColumnStylesCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/GridColumnStylesCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.gridcolumnstylescollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [GridTableStylesCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.gridtablestylescollection)

Extensions implement at [GridTableStylesCollectionR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/GridTableStylesCollectionR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.gridtablestylescollection.collectionchanged) | `CollectionChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [GroupBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox)

Extensions implement at [GroupBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/GroupBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [HtmlDocument](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument)

Extensions implement at [HtmlDocumentR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/HtmlDocumentR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ContextMenuShowing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.contextmenushowing) | `ContextMenuShowingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Focusing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.focusing) | `FocusingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LosingFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.losingfocus) | `LosingFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mousedown) | `MouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseleave) | `MouseLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mousemove) | `MouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseover) | `MouseOverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseup) | `MouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Stop](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.stop) | `StopAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [HtmlElement](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement)

Extensions implement at [HtmlElementR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/HtmlElementR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.doubleclick) | `DoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Drag](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.drag) | `DragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragEnd](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragend) | `DragEndAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragleave) | `DragLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DragOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragover) | `DragOverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Focusing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.focusing) | `FocusingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.gotfocus) | `GotFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keydown) | `KeyDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keypress) | `KeyPressAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keyup) | `KeyUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LosingFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.losingfocus) | `LosingFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.lostfocus) | `LostFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mousedown) | `MouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseenter) | `MouseEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseleave) | `MouseLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mousemove) | `MouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseover) | `MouseOverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseup) | `MouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [HtmlWindow](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow)

Extensions implement at [HtmlWindowR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/HtmlWindowR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Error](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.error) | `ErrorAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.gotfocus) | `GotFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.load) | `LoadAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.lostfocus) | `LostFocusAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Resize](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.resize) | `ResizeAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.scroll) | `ScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Unload](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.unload) | `UnloadAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [Label](https://learn.microsoft.com/dotnet/api/system.windows.forms.label)

Extensions implement at [LabelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/LabelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.label.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.label.textalignchanged) | `TextAlignChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [LinkLabel](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel)

Extensions implement at [LinkLabelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/LinkLabelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel.linkclicked) | `LinkClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TabStopChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel.tabstopchanged) | `TabStopChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ListBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox)

Extensions implement at [ListBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ListBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.drawitem) | `DrawItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MeasureItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.measureitem) | `MeasureItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.mouseclick) | `MouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.selectedindexchanged) | `SelectedIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ListControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol)

Extensions implement at [ListControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ListControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.datasourcechanged) | `DataSourceChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DisplayMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.displaymemberchanged) | `DisplayMemberChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Format](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.format) | `FormatAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormatStringChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.formatstringchanged) | `FormatStringChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FormattingEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.formattingenabledchanged) | `FormattingEnabledChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.selectedvaluechanged) | `SelectedValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ValueMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.valuememberchanged) | `ValueMemberChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ListView](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview)

Extensions implement at [ListViewR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ListViewR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AfterLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.afterlabeledit) | `AfterLabelEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.beforelabeledit) | `BeforeLabelEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CacheVirtualItems](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.cachevirtualitems) | `CacheVirtualItemsAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnclick) | `ColumnClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnReordered](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnreordered) | `ColumnReorderedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnwidthchanged) | `ColumnWidthChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ColumnWidthChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnwidthchanging) | `ColumnWidthChangingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawColumnHeader](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawcolumnheader) | `DrawColumnHeaderAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawitem) | `DrawItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawSubItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawsubitem) | `DrawSubItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [GroupCollapsedStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.groupcollapsedstatechanged) | `GroupCollapsedStateChangedAsObservable` | ❌ | ✅ | ✅ | ✅ |
| [GroupTaskLinkClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.grouptasklinkclick) | `GroupTaskLinkClickAsObservable` | ❌ | ✅ | ✅ | ✅ |
| [ItemActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemactivate) | `ItemActivateAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemcheck) | `ItemCheckAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemChecked](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemchecked) | `ItemCheckedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemdrag) | `ItemDragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemMouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemmousehover) | `ItemMouseHoverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemselectionchanged) | `ItemSelectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RetrieveVirtualItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.retrievevirtualitem) | `RetrieveVirtualItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SearchForVirtualItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.searchforvirtualitem) | `SearchForVirtualItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.selectedindexchanged) | `SelectedIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [VirtualItemsSelectionRangeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.virtualitemsselectionrangechanged) | `VirtualItemsSelectionRangeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [MainMenu](https://learn.microsoft.com/dotnet/api/system.windows.forms.mainmenu)

Extensions implement at [MainMenuR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/MainMenuR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Collapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.mainmenu.collapse) | `CollapseAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [MaskedTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox)

Extensions implement at [MaskedTextBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/MaskedTextBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [IsOverwriteModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.isoverwritemodechanged) | `IsOverwriteModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MaskChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.maskchanged) | `MaskChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MaskInputRejected](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.maskinputrejected) | `MaskInputRejectedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.textalignchanged) | `TextAlignChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TypeValidationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.typevalidationcompleted) | `TypeValidationCompletedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [MenuItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem)

Extensions implement at [MenuItemR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/MenuItemR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem.click) | `ClickAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem.drawitem) | `DrawItemAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [MeasureItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem.measureitem) | `MeasureItemAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [Popup](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem.popup) | `PopupAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [Select](https://learn.microsoft.com/dotnet/api/system.windows.forms.menuitem.select) | `SelectAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [MenuStrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip)

Extensions implement at [MenuStripR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/MenuStripR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [MenuActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip.menuactivate) | `MenuActivateAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MenuDeactivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip.menudeactivate) | `MenuDeactivateAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [MonthCalendar](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar)

Extensions implement at [MonthCalendarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/MonthCalendarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.datechanged) | `DateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DateSelected](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.dateselected) | `DateSelectedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [NotifyIcon](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon)

Extensions implement at [NotifyIconR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/NotifyIconR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BalloonTipClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipclicked) | `BalloonTipClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BalloonTipClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipclosed) | `BalloonTipClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BalloonTipShown](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipshown) | `BalloonTipShownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.doubleclick) | `DoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mouseclick) | `MouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousedoubleclick) | `MouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousedown) | `MouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousemove) | `MouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mouseup) | `MouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [NumericUpDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown)

Extensions implement at [NumericUpDownR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/NumericUpDownR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown.valuechanged) | `ValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [Panel](https://learn.microsoft.com/dotnet/api/system.windows.forms.panel)

Extensions implement at [PanelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/PanelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.panel.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [PictureBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox)

Extensions implement at [PictureBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/PictureBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [LoadCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.loadcompleted) | `LoadCompletedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LoadProgressChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.loadprogresschanged) | `LoadProgressChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.sizemodechanged) | `SizeModeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [PrintPreviewControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.printpreviewcontrol)

Extensions implement at [PrintPreviewControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/PrintPreviewControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [StartPageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.printpreviewcontrol.startpagechanged) | `StartPageChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ProgressBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.progressbar)

Extensions implement at [ProgressBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ProgressBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.progressbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [PropertyGrid](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid)

Extensions implement at [PropertyGridR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/PropertyGridR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [PropertySortChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertysortchanged) | `PropertySortChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PropertyTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertytabchanged) | `PropertyTabChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PropertyValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertyvaluechanged) | `PropertyValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedGridItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.selectedgriditemchanged) | `SelectedGridItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedObjectsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.selectedobjectschanged) | `SelectedObjectsChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [RadioButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton)

Extensions implement at [RadioButtonR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/RadioButtonR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AppearanceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton.appearancechanged) | `AppearanceChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton.checkedchanged) | `CheckedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [RichTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox)

Extensions implement at [RichTextBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/RichTextBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ContentsResized](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.contentsresized) | `ContentsResizedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [HScroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.hscroll) | `HScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ImeChange](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.imechange) | `ImeChangeAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.linkclicked) | `LinkClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Protected](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.protected) | `ProtectedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.selectionchanged) | `SelectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [VScroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.vscroll) | `VScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ScrollableControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollablecontrol)

Extensions implement at [ScrollableControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ScrollableControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollablecontrol.scroll) | `ScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ScrollBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar)

Extensions implement at [ScrollBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ScrollBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar.scroll) | `ScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar.valuechanged) | `ValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [SplitContainer](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer)

Extensions implement at [SplitContainerR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/SplitContainerR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.backgroundimagechanged) | `BackgroundImageChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SplitterMoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.splittermoved) | `SplitterMovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SplitterMoving](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.splittermoving) | `SplitterMovingAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [Splitter](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter)

Extensions implement at [SplitterR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/SplitterR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [SplitterMoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter.splittermoved) | `SplitterMovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SplitterMoving](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter.splittermoving) | `SplitterMovingAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [StatusBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.statusbar)

Extensions implement at [StatusBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/StatusBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.statusbar.drawitem) | `DrawItemAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [PanelClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.statusbar.panelclick) | `PanelClickAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [Timer](https://learn.microsoft.com/dotnet/api/system.windows.forms.timer)

Extensions implement at [TimerR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TimerR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Tick](https://learn.microsoft.com/dotnet/api/system.windows.forms.timer.tick) | `TickAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TabControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol)

Extensions implement at [TabControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TabControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Deselected](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.deselected) | `DeselectedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Deselecting](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.deselecting) | `DeselectingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.drawitem) | `DrawItemAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Selected](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selected) | `SelectedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selectedindexchanged) | `SelectedIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Selecting](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selecting) | `SelectingAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TableLayoutPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.tablelayoutpanel)

Extensions implement at [TableLayoutPanelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TableLayoutPanelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CellPaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.tablelayoutpanel.cellpaint) | `CellPaintAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TabPage](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabpage)

Extensions implement at [TabPageR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TabPageR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabpage.textchanged) | `TextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TaskDialogButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogbutton)

Extensions implement at [TaskDialogButtonR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TaskDialogButtonR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogbutton.click) | `ClickAsObservable` | ❌ | ✅ | ✅ | ✅ |

### [TaskDialogExpander](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogexpander)

Extensions implement at [TaskDialogExpanderR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TaskDialogExpanderR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ExpandedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogexpander.expandedchanged) | `ExpandedChangedAsObservable` | ❌ | ✅ | ✅ | ✅ |

### [TaskDialogPage](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage)

Extensions implement at [TaskDialogPageR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TaskDialogPageR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Created](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.created) | `CreatedAsObservable` | ❌ | ✅ | ✅ | ✅ |
| [Destroyed](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.destroyed) | `DestroyedAsObservable` | ❌ | ✅ | ✅ | ✅ |
| [HelpRequest](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.helprequest) | `HelpRequestAsObservable` | ❌ | ✅ | ✅ | ✅ |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.linkclicked) | `LinkClickedAsObservable` | ❌ | ❌ | ✅ | ✅ |

### [TaskDialogRadioButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogradiobutton)

Extensions implement at [TaskDialogRadioButtonR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TaskDialogRadioButtonR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogradiobutton.checkedchanged) | `CheckedChangedAsObservable` | ❌ | ✅ | ✅ | ✅ |

### [TaskDialogVerificationCheckBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogverificationcheckbox)

Extensions implement at [TaskDialogVerificationCheckBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TaskDialogVerificationCheckBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogverificationcheckbox.checkedchanged) | `CheckedChangedAsObservable` | ❌ | ✅ | ✅ | ✅ |

### [TextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.textbox)

Extensions implement at [TextBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TextBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textbox.textalignchanged) | `TextAlignChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TextBoxBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase)

Extensions implement at [TextBoxBaseR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TextBoxBaseR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AcceptsTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.acceptstabchanged) | `AcceptsTabChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.borderstylechanged) | `BorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [HideSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.hideselectionchanged) | `HideSelectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ModifiedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.modifiedchanged) | `ModifiedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.mouseclick) | `MouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MultilineChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.multilinechanged) | `MultilineChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolbar)

Extensions implement at [ToolBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolbar.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ButtonClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolbar.buttonclick) | `ButtonClickAsObservable` | ✅ | ❌ | ❌ | ❌ |
| [ButtonDropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolbar.buttondropdown) | `ButtonDropDownAsObservable` | ✅ | ❌ | ❌ | ❌ |

### [ToolStrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip)

Extensions implement at [ToolStripR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeginDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.begindrag) | `BeginDragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EndDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.enddrag) | `EndDragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemadded) | `ItemAddedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemclicked) | `ItemClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemremoved) | `ItemRemovedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LayoutCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.layoutcompleted) | `LayoutCompletedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LayoutStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.layoutstylechanged) | `LayoutStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [PaintGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.paintgrip) | `PaintGripAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.rendererchanged) | `RendererChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton)

Extensions implement at [ToolStripButtonR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripButtonR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton.checkedchanged) | `CheckedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton.checkstatechanged) | `CheckStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripComboBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox)

Extensions implement at [ToolStripComboBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripComboBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdown) | `DropDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdownclosed) | `DropDownClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdownstylechanged) | `DropDownStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.selectedindexchanged) | `SelectedIndexChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextUpdate](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.textupdate) | `TextUpdateAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripContentPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontentpanel)

Extensions implement at [ToolStripContentPanelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripContentPanelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontentpanel.load) | `LoadAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontentpanel.rendererchanged) | `RendererChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripControlHost](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost)

Extensions implement at [ToolStripControlHostR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripControlHostR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Enter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.enter) | `EnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keydown) | `KeyDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keypress) | `KeyPressAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keyup) | `KeyUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Leave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.leave) | `LeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Validated](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.validated) | `ValidatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Validating](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.validating) | `ValidatingAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripDropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown)

Extensions implement at [ToolStripDropDownR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripDropDownR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Closed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.closed) | `ClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Closing](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.closing) | `ClosingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Opened](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.opened) | `OpenedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Opening](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.opening) | `OpeningAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripDropDownItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem)

Extensions implement at [ToolStripDropDownItemR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripDropDownItemR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownclosed) | `DropDownClosedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownItemClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownitemclicked) | `DropDownItemClickedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownOpened](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownopened) | `DropDownOpenedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DropDownOpening](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownopening) | `DropDownOpeningAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem)

Extensions implement at [ToolStripItemR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripItemR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [BackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.backcolorchanged) | `BackColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.click) | `ClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CommandCanExecuteChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandcanexecutechanged) | `CommandCanExecuteChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [CommandChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandchanged) | `CommandChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [CommandParameterChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandparameterchanged) | `CommandParameterChangedAsObservable` | ❌ | ❌ | ✅ | ✅ |
| [DisplayStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.displaystylechanged) | `DisplayStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.doubleclick) | `DoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [EnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.enabledchanged) | `EnabledChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.forecolorchanged) | `ForeColorChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.locationchanged) | `LocationChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousedown) | `MouseDownAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseenter) | `MouseEnterAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousehover) | `MouseHoverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseleave) | `MouseLeaveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousemove) | `MouseMoveAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseup) | `MouseUpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [OwnerChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.ownerchanged) | `OwnerChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Paint](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.paint) | `PaintAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [QueryAccessibilityHelp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.queryaccessibilityhelp) | `QueryAccessibilityHelpAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.righttoleftchanged) | `RightToLeftChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [SelectedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.selectedchanged) | `SelectedChangedAsObservable` | ❌ | ❌ | ❌ | ✅ |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.textchanged) | `TextChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [VisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.visiblechanged) | `VisibleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripManager](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmanager)

Extensions implement at [ToolStripManagerR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripManagerR3Extends.cs).

> [!NOTE]
> `RendererChanged` event is static event.
> So `RendererChangedAsObservable` method is static method.
> 
> Usage:
>
> ```csharp
> ToolStripManagerR3Extends.RendererChangedAsObservable().Subscribe(_ =>
> {
>     // do something
> });
> ```

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmanager.rendererchanged) | `RendererChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripMenuItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem)

Extensions implement at [ToolStripMenuItemR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripMenuItemR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem.checkedchanged) | `CheckedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem.checkstatechanged) | `CheckStateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel)

Extensions implement at [ToolStripPanelR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripPanelR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel.rendererchanged) | `RendererChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripProgressBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripprogressbar)

Extensions implement at [ToolStripProgressBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripProgressBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripprogressbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripRenderer](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer)

Extensions implement at [ToolStripRendererR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripRendererR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [RenderArrow](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderarrow) | `RenderArrowAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderbuttonbackground) | `RenderButtonBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderDropDownButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderdropdownbuttonbackground) | `RenderDropDownButtonBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendergrip) | `RenderGripAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderImageMargin](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderimagemargin) | `RenderImageMarginAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderItemBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitembackground) | `RenderItemBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemcheck) | `RenderItemCheckAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderItemImage](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemimage) | `RenderItemImageAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderItemText](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemtext) | `RenderItemTextAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderLabelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderlabelbackground) | `RenderLabelBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderMenuItemBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendermenuitembackground) | `RenderMenuItemBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderOverflowButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderoverflowbuttonbackground) | `RenderOverflowButtonBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderSeparator](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderseparator) | `RenderSeparatorAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderSplitButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendersplitbuttonbackground) | `RenderSplitButtonBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderStatusStripSizingGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderstatusstripsizinggrip) | `RenderStatusStripSizingGripAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderToolStripBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripbackground) | `RenderToolStripBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderToolStripBorder](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripborder) | `RenderToolStripBorderAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderToolStripContentPanelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripcontentpanelbackground) | `RenderToolStripContentPanelBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderToolStripPanelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstrippanelbackground) | `RenderToolStripPanelBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RenderToolStripStatusLabelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripstatuslabelbackground) | `RenderToolStripStatusLabelBackgroundAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripSplitButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton)

Extensions implement at [ToolStripSplitButtonR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripSplitButtonR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [ButtonClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.buttonclick) | `ButtonClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ButtonDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.buttondoubleclick) | `ButtonDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DefaultItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.defaultitemchanged) | `DefaultItemChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolStripTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox)

Extensions implement at [ToolStripTextBoxR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolStripTextBoxR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AcceptsTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.acceptstabchanged) | `AcceptsTabChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.borderstylechanged) | `BorderStyleChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [HideSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.hideselectionchanged) | `HideSelectionChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ModifiedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.modifiedchanged) | `ModifiedChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.readonlychanged) | `ReadOnlyChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [TextBoxTextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.textboxtextalignchanged) | `TextBoxTextAlignChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip)

Extensions implement at [ToolTipR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ToolTipR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Draw](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip.draw) | `DrawAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Popup](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip.popup) | `PopupAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TrackBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar)

Extensions implement at [TrackBarR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TrackBarR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.scroll) | `ScrollAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.valuechanged) | `ValueChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [TreeView](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview)

Extensions implement at [TreeViewR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/TreeViewR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AfterCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.aftercheck) | `AfterCheckAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AfterCollapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.aftercollapse) | `AfterCollapseAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AfterExpand](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterexpand) | `AfterExpandAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AfterLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterlabeledit) | `AfterLabelEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AfterSelect](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterselect) | `AfterSelectAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforecheck) | `BeforeCheckAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeCollapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforecollapse) | `BeforeCollapseAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeExpand](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforeexpand) | `BeforeExpandAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforelabeledit) | `BeforeLabelEditAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [BeforeSelect](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforeselect) | `BeforeSelectAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [DrawNode](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.drawnode) | `DrawNodeAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ItemDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.itemdrag) | `ItemDragAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [NodeMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemouseclick) | `NodeMouseClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [NodeMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemousedoubleclick) | `NodeMouseDoubleClickAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [NodeMouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemousehover) | `NodeMouseHoverAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [UpDownBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase)

Extensions implement at [UpDownBaseR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/UpDownBaseR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [UserControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol)

Extensions implement at [UserControlR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/UserControlR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.autosizechanged) | `AutoSizeChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [AutoValidateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.autovalidatechanged) | `AutoValidateChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.load) | `LoadAsObservable` | ✅ | ✅ | ✅ | ✅ |

### [WebBrowser](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser)

Extensions implement at [WebBrowserR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/WebBrowserR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [DocumentCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.documentcompleted) | `DocumentCompletedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [FileDownload](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.filedownload) | `FileDownloadAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Navigated](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.navigated) | `NavigatedAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [Navigating](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.navigating) | `NavigatingAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [NewWindow](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.newwindow) | `NewWindowAsObservable` | ✅ | ✅ | ✅ | ✅ |
| [ProgressChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.progresschanged) | `ProgressChangedAsObservable` | ✅ | ✅ | ✅ | ✅ |

## [System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel) events from `AsObservable` method

### [Component](https://learn.microsoft.com/dotnet/api/system.componentmodel.component)

Extensions implement at [ComponentR3Extends.cs](https://github.com/w-red/R3Extends4WinForms/tree/master/src/ComponentR3Extends.cs).

| Event | AsObservable method | 472 | Net6 | Net8 | Net10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| [Disposed](https://learn.microsoft.com/dotnet/api/system.componentmodel.component.disposed) | `DisposedAsObservable` | ✅ | ✅ | ✅ | ✅ |

