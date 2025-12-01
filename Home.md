# R3Extends4WinForms API reference

R3Extends4WinForms is the extension methods for [System.Windows.WinForms](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms) for [R3](https://github.com/Cysharp/R3).
## [System.Windows.Forms](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms) events from `AsObservable` method
The extension methods used in R3Extends are as follows:
```csharp
/// Any event<AnyEventHandler> as Observable...
public Observable<AnyEventHandler> AnyEventAsObservable(CancellationToken tkn = default)
```
You can use R3Extends4WinForms to extension methods *whole [System.Windows.WinForms](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms) events* as [R3](https://github.com/Cysharp/R3)'s `Observable`, to call `AnyEventAsObservable`.

### [Application](https://learn.microsoft.com/dotnet/api/system.windows.forms.application)
Extensions implement at ApplicationR3Extends.
| Event                                                                                                            | AsObservable method           |
| ---------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [ApplicationExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.applicationexit) | `ApplicationExitAsObservable` |
| [EnterThreadModal](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.enterthreadmodal) | `EnterThreadModalAsObservable` |
| [Idle](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.idle) | `IdleAsObservable` |
| [LeaveThreadModal](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.leavethreadmodal) | `LeaveThreadModalAsObservable` |
| [ThreadException](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.threadexception) | `ThreadExceptionAsObservable` |
| [ThreadExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.application.threadexit) | `ThreadExitAsObservable` |


### [ApplicationContext](https://learn.microsoft.com/dotnet/api/system.windows.forms.applicationcontext)
Extensions implement at ApplicationContextR3Extends.

| Event                                                                                                   | AsObservable method      |
| ------------------------------------------------------------------------------------------------------- | ------------------------ |
| [ThreadExit](https://learn.microsoft.com/dotnet/api/system.windows.forms.applicationcontext.threadexit) | `ThreadExitAsObservable` |

### [AutoCompleteStringCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.autocompletestringcollection)
Extensions implement AutoCompleteStringCollectionR3Extends.

| Event                                                                                                                           | AsObservable method             |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.autocompletestringcollection.collectionchanged) | `CollectionChangedAsObservable` |

### [AxHost](https://learn.microsoft.com/dotnet/api/system.windows.forms.axhost)
Extensions implement at AxHostR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [BindableComponent](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.bindablecomponent)
Extensions implement at BindableComponentR3Extends.
> [!CAUTION] 
> [BindableComponent](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.bindablecomponent) enabled at [NET7_OR_GREATER](https://devblogs.microsoft.com/dotnet/winforms-enhancements-in-dotnet-7/#databinding-improvements).

| Event                                                                                                                        | AsObservable method                |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| [BindingContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindablecomponent.bindingcontextchanged) | `BindingContextChangedAsObervable` |

### [BindingContext](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingcontext)
Extensions implement at BindingContextR3Extends.

| Event                                                                                                                   | AsObservable method             |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.bindingcontext.collectionchanged) | `CollectionChangedAsObservable` |

### [BindingManagerBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase)
Extensions implement at BindingManagerBaseR3Extends.

| Event                                                                                                                   | AsObservable method              |
| ----------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.bindingcomplete)       | `BindingCompleteAsObservable`    |
| [CurrentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.currentchanged)         | `CurrentChangedAsObservable`     |
| [CurrentItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.currentitemchanged) | `CurrentItemChangedAsObservable` |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.dataerror)                   | `DataErrorAsObservable`          |
| [PositionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingmanagerbase.positionchanged)       | `PositionChangedAsObservable`    |

### [BindingNavigator](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingnavigator)
Extensions implement at BindingNavigatorR3Extends.

| Event                                                                                                     | AsObservable method        |
| --------------------------------------------------------------------------------------------------------- | -------------------------- |
| [RefreshItems](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingnavigator.refreshitems) | `RefreshItemsAsObservable` |

### [Binding](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding)
Extensions implement at BindingR3Extends.

| Event                                                                                                  | AsObservable method           |
| ------------------------------------------------------------------------------------------------------ | ----------------------------- |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.bindingcomplete) | `BindingCompleteAsObservable` |
| [Format](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.format)                   | `FormatAsObservable`          |
| [Parse](https://learn.microsoft.com/dotnet/api/system.windows.forms.binding.parse)                     | `ParseAsObservable`           |

### [BindingSource](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource)
Extensions implement at BindingSourceR3Extends.

| Event                                                                                                              | AsObservable method              |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| [AddingNew](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.addingnew)                   | `AddingNewAsObservable`          |
| [BindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.bindingcomplete)       | `BindingCompleteAsObservable`    |
| [CurrentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.currentchanged)         | `CurrentChangedAsObservable`     |
| [CurrentItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.currentitemchanged) | `CurrentItemChangedAsObservable` |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.dataerror)                   | `DataErrorAsObservable`          |
| [DataMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.datamemberchanged)   | `DataMemberChangedAsObservable`  |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.datasourcechanged)   | `DataSourceChangedAsObservable`  |
| [ListChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.listchanged)               | `ListChangedAsObservable`        |
| [PositionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingsource.positionchanged)       | `PositionChangedAsObservable`    |

### [BindingsCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection)
Extensions implement at BindingsCollectionR3Extends.

| Event                                                                                                                   | AsObservable method              |
| ----------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection.collectionchanged)   | `CollectionChangedAsObservable`  |
| [CollectionChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.bindingscollection.collectionchanging) | `CollectionChangingAsObservable` |

### [ButtonBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase)
Extensions implement at ButtonBaseR3Extends.

| Event                                                                                                                                                | AsObservable method                    | Memo                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.autosizechanged)                                            | `AutoSizeChangedAsObservable`          |                                                                                                                          |
| [CommandCanExecuteChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandcanexecutechanged?view=windowsdesktop-10.0) | `CommandCanExecuteChangedAsObservable` | [NET7_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [CommandChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandchanged)                                              | `CommandChangedAsObservable`           | [NET7_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [CommandParameterChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.buttonbase.commandparameterchanged?view=windowsdesktop-10.0)   | `CommandParameterChanged`              | [NET7_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |

### [Button](https://learn.microsoft.com/dotnet/api/system.windows.forms.button)
Extensions implement at ButtonR3Extends.

| Event                                                                                                   | AsObservable method            |
| ------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.button.doubleclick)           | `DoubleClickAsObservable`      |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.button.mousedoubleclick) | `MouseDoubleClickAsObservable` |

### [CheckBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox)
Extensions implement at CheckBoxR3Extends.

| Event                                                                                                       | AsObservable method             |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [AppearanceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.appearancechanged) | `AppearanceChangedAsObservable` |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.checkstatechanged) | `CheckStateChangedAsObservable` |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkbox.checkedchanged)       | `CheckedChangedAsObservable`    |

### [CheckedListBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox)
Extensions implement at CheckedListBoxR3Extends.

| Event                                                                                               | AsObservable method      |
| --------------------------------------------------------------------------------------------------- | ------------------------ |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.click)           | `ClickAsObservable`      |
| [ItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.itemcheck)   | `ItemCheckAsObservable`  |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.checkedlistbox.mouseclick) | `MouseClickAsObservable` |

### [ComboBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox)
Extensions implement at ComboBoxR3Extends.

| Event                                                                                                                     | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.drawitem)                                 | `DrawItemAsObservable`                 |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdown)                                 | `DropDownAsObservable`                 |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdownclosed)                     | `DropDownClosedAsObservable`           |
| [DropDownStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.dropdownstylechanged)         | `DropDownStyleChangedAsObservable`     |
| [MeasureItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.measureitem)                           | `MeasureItemAsObservable`              |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.selectedindexchanged)         | `SelectedIndexChangedAsObservable`     |
| [SelectionChangeCommitted](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.selectionchangecommitted) | `SelectionChangeCommittedAsObservable` |
| [TextUpdate](https://learn.microsoft.com/dotnet/api/system.windows.forms.combobox.textupdate)                             | `TextUpdateAsObservable`               |

### [CommonDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.commondialog)
Extensions implement at CommonDialogR3Extends.

| Event                                                                                               | AsObservable method       |
| --------------------------------------------------------------------------------------------------- | ------------------------- |
| [HelpRequest](https://learn.microsoft.com/dotnet/api/system.windows.forms.commondialog.helprequest) | `HelpRequestAsObservable` |

### [Component](https://learn.microsoft.com/dotnet/api/system.componentmodel.component)
Extensions implement at ComponentR3Extends.

| Event                                                                                       | AsObservable method    |
| ------------------------------------------------------------------------------------------- | ---------------------- |
| [Disposed](https://learn.microsoft.com/dotnet/api/system.componentmodel.component.disposed) | `DisposedAsObservable` |

### [ContainerControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.containercontrol)
Extensions implement at ContainerControlR3Extends.

| Event                                                                                                                         | AsObservable method               |
| ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [AutoValidateChanged](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.containercontrol.autovalidatechanged) | `AutoValidateChangedAsObservable` |

### [ControlBindingsCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.controlbindingscollection)
Extensions implement at ControlBindingsCollectionR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |
### [Control](https://learn.microsoft.com/dotnet/api/system.windows.forms.control)
Extensions implement at ControlR3Extends.

| Event                                                                                                                            | AsObservable method                        | Memo                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| [BackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backcolorchanged)                         | `BackColorChangedAsObservable`             |                                                                                                                          |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backgroundimagechanged)             | `BackgroundImageChangedAsObservable`       |                                                                                                                          |
| [BackgroundImageLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.backgroundimagelayoutchanged) | `BackgroundImageLayoutChangedAsObservable` |                                                                                                                          |
| [BindingContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.bindingcontextchanged)               | `BindingContextChangedAsObservable`        |                                                                                                                          |
| [CausesValidationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.causesvalidationchanged)           | `CausesValidationChangedAsObservable`      |                                                                                                                          |
| [ChangeUICues](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.changeuicues)                                 | `ChangeUICuesAsObservable`                 |                                                                                                                          |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.click)                                               | `ClickAsObservable`                        |                                                                                                                          |
| [ClientSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.clientsizechanged)                       | `ClientSizeChangedAsObservable`            |                                                                                                                          |
| [ContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.contextmenustripchanged)           | `ContextMenuStripChangedAsObservable`      |                                                                                                                          |
| [ControlAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.controladded)                                 | `ControlAddedAsObservable`                 |                                                                                                                          |
| [ControlRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.controlremoved)                             | `ControlRemovedAsObservable`               |                                                                                                                          |
| [CursorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.cursorchanged)                               | `CursorChangedAsObservable`                |                                                                                                                          |
| [DataContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.datacontextchanged)                     | `DataContextChangedAsObservable`           | [NET7_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [DockChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dockchanged)                                   | `DockChangedAsObservable`                  |                                                                                                                          |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.doubleclick)                                   | `DoubleClickAsObservable`                  |                                                                                                                          |
| [DpiChangedAfterParent](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dpichangedafterparent)               | `DpiChangedAfterParentAsObservable`        |                                                                                                                          |
| [DpiChangedBeforeParent](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dpichangedbeforeparent)             | `DpiChangedBeforeParentAsObservable`       |                                                                                                                          |
| [DragDrop](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragdrop)                                         | `DragDropAsObservable`                     |                                                                                                                          |
| [DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragenter)                                       | `DragEnterAsObservable`                    |                                                                                                                          |
| [DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragleave)                                       | `DragLeaveAsObservable`                    |                                                                                                                          |
| [DragOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.dragover)                                         | `DragOverAsObservable`                     |                                                                                                                          |
| [EnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.enabledchanged)                             | `EnabledChangedAsObservable`               |                                                                                                                          |
| [Enter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.enter)                                               | `EnterAsObservable`                        |                                                                                                                          |
| [FontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.fontchanged)                                   | `FontChangedAsObservable`                  |                                                                                                                          |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.forecolorchanged)                         | `ForeColorChangedAsObservable`             |                                                                                                                          |
| [GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.givefeedback)                                 | `GiveFeedbackAsObservable`                 |                                                                                                                          |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.gotfocus)                                         | `GotFocusAsObservable`                     |                                                                                                                          |
| [HandleCreated](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.handlecreated)                               | `HandleCreatedAsObservable`                |                                                                                                                          |
| [HandleDestroyed](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.handledestroyed)                           | `HandleDestroyedAsObservable`              |                                                                                                                          |
| [HelpRequested](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.helprequested)                               | `HelpRequestedAsObservable`                |                                                                                                                          |
| [ImeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.imemodechanged)                             | `ImeModeChangedAsObservable`               |                                                                                                                          |
| [Invalidated](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.invalidated)                                   | `InvalidatedAsObservable`                  |                                                                                                                          |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keydown)                                           | `KeyDownAsObservable`                      |                                                                                                                          |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keypress)                                         | `KeyPressAsObservable`                     |                                                                                                                          |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.keyup)                                               | `KeyUpAsObservable`                        |                                                                                                                          |
| [Layout](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.layout)                                             | `LayoutAsObservable`                       |                                                                                                                          |
| [Leave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.leave)                                               | `LeaveAsObservable`                        |                                                                                                                          |
| [LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.locationchanged)                           | `LocationChangedAsObservable`              |                                                                                                                          |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.lostfocus)                                       | `LostFocusAsObservable`                    |                                                                                                                          |
| [MarginChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.marginchanged)                               | `MarginChangedAsObservable`                |                                                                                                                          |
| [MouseCaptureChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousecapturechanged)                   | `MouseCaptureChangedAsObservable`          |                                                                                                                          |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseclick)                                     | `MouseClickAsObservable`                   |                                                                                                                          |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousedoubleclick)                         | `MouseDoubleClickAsObservable`             |                                                                                                                          |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousedown)                                       | `MouseDownAsObservable`                    |                                                                                                                          |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseenter)                                     | `MouseEnterAsObservable`                   |                                                                                                                          |
| [MouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousehover)                                     | `MouseHoverAsObservable`                   |                                                                                                                          |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseleave)                                     | `MouseLeaveAsObservable`                   |                                                                                                                          |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousemove)                                       | `MouseMoveAsObservable`                    |                                                                                                                          |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mouseup)                                           | `MouseUpAsObservable`                      |                                                                                                                          |
| [MouseWheel](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.mousewheel)                                     | `MouseWheelAsObservable`                   |                                                                                                                          |
| [Move](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.move)                                                 | `MoveAsObservable`                         |                                                                                                                          |
| [PaddingChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.paddingchanged)                             | `PaddingChangedAsObservable`               |                                                                                                                          |
| [Paint](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.paint)                                               | `PaintAsObservable`                        |                                                                                                                          |
| [ParentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.parentchanged)                               | `ParentChangedAsObservable`                |                                                                                                                          |
| [PreviewKeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.previewkeydown)                             | `PreviewKeyDownAsObservable`               |                                                                                                                          |
| [QueryAccessibilityHelp](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.queryaccessibilityhelp)             | `QueryAccessibilityHelpAsObservable`       |                                                                                                                          |
| [QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.querycontinuedrag)                       | `QueryContinueDragAsObservable`            |                                                                                                                          |
| [RegionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.regionchanged)                               | `RegionChangedAsObservable`                |                                                                                                                          |
| [Resize](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.resize)                                             | `ResizeAsObservable`                       |                                                                                                                          |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.righttoleftchanged)                     | `RightToLeftChangedAsObservable`           |                                                                                                                          |
| [SizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.sizechanged)                                   | `SizeChangedAsObservable`                  |                                                                                                                          |
| [StyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.stylechanged)                                 | `StyleChangedAsObservable`                 |                                                                                                                          |
| [SystemColorsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.systemcolorschanged)                   | `SystemColorsChangedAsObservable`          |                                                                                                                          |
| [TabIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.tabindexchanged)                           | `TabIndexChangedAsObservable`              |                                                                                                                          |
| [TabStopChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.tabstopchanged)                             | `TabStopChangedAsObservable`               |                                                                                                                          |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.textchanged)                                   | `TextChangedAsObservable`                  |                                                                                                                          |
| [Validated](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.validated)                                       | `ValidatedAsObservable`                    |                                                                                                                          |
| [Validating](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.validating)                                     | `ValidatingAsObservable`                   |                                                                                                                          |
| [VisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.control.visiblechanged)                             | `VisibleChangedAsObservable`               |                                                                                                                          |

### [CurrencyManager](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager)
Extensions implement at CurrencyManagerR3Extends.

| Event                                                                                                          | AsObservable method           |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [ItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.itemchanged)         | `ItemChangedAsObservable`     |
| [ListChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.listchanged)         | `ListChangedAsObservable`     |
| [MetaDataChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.currencymanager.metadatachanged) | `MetaDataChangedAsObservable` |

### [DataGridViewCellCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcellcollection)
Extensions implement at DataGridViewCellCollectionR3Extends.

| Event                                                                                                                         | AsObservable method             |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcellcollection.collectionchanged) | `CollectionChangedAsObservable` |

### [DataGridViewColumnCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcolumncollection)
Extensions implement at DataGridViewColumnCollectionR3Extends.

| Event                                                                                                                         | AsObservable method             |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewcellcollection.collectionchanged) | `CollectionChangedAsObservable` |

### [DataGridView](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview)
Extensions implement at DataGridViewR3Extends.

| Event                                                                                                                                                     | AsObservable method                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [AllowUserToAddRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoaddrowschanged)                           | `AllowUserToAddRowsChangedAsObservable`              |
| [AllowUserToDeleteRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertodeleterowschanged)                     | `AllowUserToDeleteRowsChangedAsObservable`           |
| [AllowUserToOrderColumnsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoordercolumnschanged)                 | `AllowUserToOrderColumnsChangedAsObservable`         |
| [AllowUserToResizeColumnsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoresizecolumnschanged)               | `AllowUserToResizeColumnsChangedAsObservable`        |
| [AllowUserToResizeRowsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.allowusertoresizerowschanged)                     | `AllowUserToResizeRowsChangedAsObservable`           |
| [AlternatingRowsDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.alternatingrowsdefaultcellstylechanged) | `AlternatingRowsDefaultCellStyleChangedAsObservable` |
| [AutoGenerateColumnsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autogeneratecolumnschanged)                         | `AutoGenerateColumnsChangedAsObservable`             |
| [AutoSizeColumnModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizecolumnmodechanged)                           | `AutoSizeColumnModeChangedAsObservable`              |
| [AutoSizeColumnsModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizecolumnsmodechanged)                         | `AutoSizeColumnsModeChangedAsObservable`             |
| [AutoSizeRowsModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.autosizerowsmodechanged)                               | `AutoSizeRowsModeChangedAsObservable`                |
| [BackgroundColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.backgroundcolorchanged)                                 | `BackgroundColorChangedAsObservable`                 |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.borderstylechanged)                                         | `BorderStyleChangedAsObservable`                     |
| [CancelRowEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cancelrowedit)                                                   | `CancelRowEditAsObservable`                          |
| [CellBeginEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellbeginedit)                                                   | `CellBeginEditAsObservable`                          |
| [CellBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellborderstylechanged)                                 | `CellBorderStyleChangedAsObservable`                 |
| [CellClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellclick)                                                           | `CellClickAsObservable`                              |
| [CellContentClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontentclick)                                             | `CellContentClickAsObservable`                       |
| [CellContentDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontentdoubleclick)                                 | `CellContentDoubleClickAsObservable`                 |
| [CellContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontextmenustripchanged)                       | `CellContextMenuStripChangedAsObservable`            |
| [CellContextMenuStripNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellcontextmenustripneeded)                         | `CellContextMenuStripNeededAsObservable`             |
| [CellDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celldoubleclick)                                               | `CellDoubleClickAsObservable`                        |
| [CellEndEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellendedit)                                                       | `CellEndEditAsObservable`                            |
| [CellEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellenter)                                                           | `CellEnterAsObservable`                              |
| [CellErrorTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellerrortextchanged)                                     | `CellErrorTextChangedAsObservable`                   |
| [CellErrorTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellerrortextneeded)                                       | `CellErrorTextNeededAsObservable`                    |
| [CellFormatting](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellformatting)                                                 | `CellFormattingAsObservable`                         |
| [CellLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellleave)                                                           | `CellLeaveAsObservable`                              |
| [CellMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseclick)                                                 | `CellMouseClickAsObservable`                         |
| [CellMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousedoubleclick)                                     | `CellMouseDoubleClickAsObservable`                   |
| [CellMouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousedown)                                                   | `CellMouseDownAsObservable`                          |
| [CellMouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseenter)                                                 | `CellMouseEnterAsObservable`                         |
| [CellMouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseleave)                                                 | `CellMouseLeaveAsObservable`                         |
| [CellMouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmousemove)                                                   | `CellMouseMoveAsObservable`                          |
| [CellMouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellmouseup)                                                       | `CellMouseUpAsObservable`                            |
| [CellPainting](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellpainting)                                                     | `CellPaintingAsObservable`                           |
| [CellParsing](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellparsing)                                                       | `CellParsingAsObservable`                            |
| [CellStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstatechanged)                                             | `CellStateChangedAsObservable`                       |
| [CellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstylechanged)                                             | `CellStyleChangedAsObservable`                       |
| [CellStyleContentChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellstylecontentchanged)                               | `CellStyleContentChangedAsObservable`                |
| [CellToolTipTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celltooltiptextchanged)                                 | `CellToolTipTextChangedAsObservable`                 |
| [CellToolTipTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.celltooltiptextneeded)                                   | `CellToolTipTextNeededAsObservable`                  |
| [CellValidated](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalidated)                                                   | `CellValidatedAsObservable`                          |
| [CellValidating](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalidating)                                                 | `CellValidatingAsObservable`                         |
| [CellValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvaluechanged)                                             | `CellValueChangedAsObservable`                       |
| [CellValueNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvalueneeded)                                               | `CellValueNeededAsObservable`                        |
| [CellValuePushed](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.cellvaluepushed)                                               | `CellValuePushedAsObservable`                        |
| [ColumnAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnadded)                                                       | `ColumnAddedAsObservable`                            |
| [ColumnContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columncontextmenustripchanged)                   | `ColumnContextMenuStripChangedAsObservable`          |
| [ColumnDataPropertyNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndatapropertynamechanged)                   | `ColumnDataPropertyNameChangedAsObservable`          |
| [ColumnDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndefaultcellstylechanged)                   | `ColumnDefaultCellStyleChangedAsObservable`          |
| [ColumnDisplayIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndisplayindexchanged)                           | `ColumnDisplayIndexChangedAsObservable`              |
| [ColumnDividerDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndividerdoubleclick)                             | `ColumnDividerDoubleClickAsObservable`               |
| [ColumnDividerWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columndividerwidthchanged)                           | `ColumnDividerWidthChangedAsObservable`              |
| [ColumnHeaderCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadercellchanged)                               | `ColumnHeaderCellChangedAsObservable`                |
| [ColumnHeaderMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadermouseclick)                                 | `ColumnHeaderMouseClickAsObservable`                 |
| [ColumnHeaderMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadermousedoubleclick)                     | `ColumnHeaderMouseDoubleClickAsObservable`           |
| [ColumnHeadersBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersborderstylechanged)               | `ColumnHeadersBorderStyleChangedAsObservable`        |
| [ColumnHeadersDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersdefaultcellstylechanged)     | `ColumnHeadersDefaultCellStyleChangedAsObservable`   |
| [ColumnHeadersHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersheightchanged)                         | `ColumnHeadersHeightChangedAsObservable`             |
| [ColumnHeadersHeightSizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnheadersheightsizemodechanged)         | `ColumnHeadersHeightSizeModeChangedAsObservable`     |
| [ColumnMinimumWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnminimumwidthchanged)                           | `ColumnMinimumWidthChangedAsObservable`              |
| [ColumnNameChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnnamechanged)                                           | `ColumnNameChangedAsObservable`                      |
| [ColumnRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnremoved)                                                   | `ColumnRemovedAsObservable`                          |
| [ColumnSortModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnsortmodechanged)                                   | `ColumnSortModeChangedAsObservable`                  |
| [ColumnStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnstatechanged)                                         | `ColumnStateChangedAsObservable`                     |
| [ColumnToolTipTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columntooltiptextchanged)                             | `ColumnToolTipTextChangedAsObservable`               |
| [ColumnWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.columnwidthchanged)                                         | `ColumnWidthChangedAsObservable`                     |
| [CurrentCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.currentcellchanged)                                         | `CurrentCellChangedAsObservable`                     |
| [CurrentCellDirtyStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.currentcelldirtystatechanged)                     | `CurrentCellDirtyStateChangedAsObservable`           |
| [DataBindingComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.databindingcomplete)                                       | `DataBindingCompleteAsObservable`                    |
| [DataError](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.dataerror)                                                           | `DataErrorAsObservable`                              |
| [DataMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.datamemberchanged)                                           | `DataMemberChangedAsObservable`                      |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.datasourcechanged)                                           | `DataSourceChangedAsObservable`                      |
| [DefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.defaultcellstylechanged)                               | `DefaultCellStyleChangedAsObservable`                |
| [DefaultValuesNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.defaultvaluesneeded)                                       | `DefaultValuesNeededAsObservable`                    |
| [EditModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.editmodechanged)                                               | `EditModeChangedAsObservable`                        |
| [EditingControlShowing](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.editingcontrolshowing)                                   | `EditingControlShowingAsObservable`                  |
| [FontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.fontchanged)                                                       | `FontChangedAsObservable`                            |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.forecolorchanged)                                             | `ForeColorChangedAsObservable`                       |
| [GridColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.gridcolorchanged)                                             | `GridColorChangedAsObservable`                       |
| [MultiSelectChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.multiselectchanged)                                         | `MultiSelectChangedAsObservable`                     |
| [NewRowNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.newrowneeded)                                                     | `NewRowNeededAsObservable`                           |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.readonlychanged)                                               | `ReadOnlyChangedAsObservable`                        |
| [RowContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowcontextmenustripchanged)                         | `RowContextMenuStripChangedAsObservable`             |
| [RowContextMenuStripNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowcontextmenustripneeded)                           | `RowContextMenuStripNeededAsObservable`              |
| [RowDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdefaultcellstylechanged)                         | `RowDefaultCellStyleChangedAsObservable`             |
| [RowDirtyStateNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdirtystateneeded)                                       | `RowDirtyStateNeededAsObservable`                    |
| [RowDividerDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdividerdoubleclick)                                   | `RowDividerDoubleClickAsObservable`                  |
| [RowDividerHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowdividerheightchanged)                               | `RowDividerHeightChangedAsObservable`                |
| [RowEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowenter)                                                             | `RowEnterAsObservable`                               |
| [RowErrorTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowerrortextchanged)                                       | `RowErrorTextChangedAsObservable`                    |
| [RowErrorTextNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowerrortextneeded)                                         | `RowErrorTextNeededAsObservable`                     |
| [RowHeaderCellChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadercellchanged)                                     | `RowHeaderCellChangedAsObservable`                   |
| [RowHeaderMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadermouseclick)                                       | `RowHeaderMouseClickAsObservable`                    |
| [RowHeaderMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadermousedoubleclick)                           | `RowHeaderMouseDoubleClickAsObservable`              |
| [RowHeadersBorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadersborderstylechanged)                     | `RowHeadersBorderStyleChangedAsObservable`           |
| [RowHeadersDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheadersdefaultcellstylechanged)           | `RowHeadersDefaultCellStyleChangedAsObservable`      |
| [RowHeadersWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheaderswidthchanged)                                 | `RowHeadersWidthChangedAsObservable`                 |
| [RowHeadersWidthSizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheaderswidthsizemodechanged)                 | `RowHeadersWidthSizeModeChangedAsObservable`         |
| [RowHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightchanged)                                             | `RowHeightChangedAsObservable`                       |
| [RowHeightInfoNeeded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightinfoneeded)                                       | `RowHeightInfoNeededAsObservable`                    |
| [RowHeightInfoPushed](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowheightinfopushed)                                       | `RowHeightInfoPushedAsObservable`                    |
| [RowLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowleave)                                                             | `RowLeaveAsObservable`                               |
| [RowMinimumHeightChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowminimumheightchanged)                               | `RowMinimumHeightChangedAsObservable`                |
| [RowPostPaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowpostpaint)                                                     | `RowPostPaintAsObservable`                           |
| [RowPrePaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowprepaint)                                                       | `RowPrePaintAsObservable`                            |
| [RowStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowstatechanged)                                               | `RowStateChangedAsObservable`                        |
| [RowUnshared](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowunshared)                                                       | `RowUnsharedAsObservable`                            |
| [RowValidated](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowvalidated)                                                     | `RowValidatedAsObservable`                           |
| [RowValidating](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowvalidating)                                                   | `RowValidatingAsObservable`                          |
| [RowsAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsadded)                                                           | `RowsAddedAsObservable`                              |
| [RowsDefaultCellStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsdefaultcellstylechanged)                       | `RowsDefaultCellStyleChangedAsObservable`            |
| [RowsRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.rowsremoved)                                                       | `RowsRemovedAsObservable`                            |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.scroll)                                                                 | `ScrollAsObservable`                                 |
| [SelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.selectionchanged)                                             | `SelectionChangedAsObservable`                       |
| [SortCompare](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.sortcompare)                                                       | `SortCompareAsObservable`                            |
| [Sorted](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.sorted)                                                                 | `SortedAsObservable`                                 |
| [UserAddedRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.useraddedrow)                                                     | `UserAddedRowAsObservable`                           |
| [UserDeletedRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.userdeletedrow)                                                 | `UserDeletedRowAsObservable`                         |
| [UserDeletingRow](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridview.userdeletingrow)                                               | `UserDeletingRowAsObservable`                        |

### [DataGridViewRowCollection](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewrowcollection)
Extensions implement at DataGridViewRowCollectionR3Extends.

| Event                                                                                                                        | AsObservable method             |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CollectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datagridviewrowcollection.collectionchanged) | `CollectionChangedAsObservable` |

### [DateTimePicker](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker)
Extensions implement at DateTimePickerR3Extends.

| Event                                                                                                                           | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [CloseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.closeup)                                   | `CloseUpAsObservable`                  |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.dropdown)                                 | `DropDownAsObservable`                 |
| [FormatChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.formatchanged)                       | `FormatChangedAsObservable`            |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.textchanged)                           | `TextChangedAsObservable`              |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.datetimepicker.valuechanged)                         | `ValueChangedAsObservable`             |

### [DomainUpDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.domainupdown)
Extensions implement at DomainUpDownR3Extends.

| Event                                                                                                               | AsObservable method               |
| ------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [SelectedItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.domainupdown.selecteditemchanged) | `SelectedItemChangedAsObservable` |

### [ErrorProvider](https://learn.microsoft.com/dotnet/api/system.windows.forms.errorprovider)
Extensions implement at ErrorProviderR3Extends.

| Event                                                                                                              | AsObservable method              |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.errorprovider.righttoleftchanged) | `RightToLeftChangedAsObservable` |

### [FileDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.filedialog)
Extensions implement at FileDialogR3Extends.

| Event                                                                                   | AsObservable method  |
| --------------------------------------------------------------------------------------- | -------------------- |
| [FileOk](https://learn.microsoft.com/dotnet/api/system.windows.forms.filedialog.fileok) | `FileOkAsObservable` |

### [FolderBrowserDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.folderbrowserdialog)
Extensions implement at FolderBrowserDialogR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [FontDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.fontdialog)
Extensions implement at FontDialogR3Extends.

| Event                                                                                 | AsObservable method |
| ------------------------------------------------------------------------------------- | ------------------- |
| [Apply](https://learn.microsoft.com/dotnet/api/system.windows.forms.fontdialog.apply) | `ApplyAsObservable` |

### [Form](https://learn.microsoft.com/dotnet/api/system.windows.forms.form)
Extensions implement at FormR3Extends.

| Event                                                                                                                 | AsObservable method                    | Memo                                                                                                                                              |
| --------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Activated](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.activated)                               | `ActivatedAsObservable`                |                                                                                                                                                   |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.autosizechanged)                   | `AutoSizeChangedAsObservable`          |                                                                                                                                                   |
| [AutoValidateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.autovalidatechanged)           | `AutoValidateChangedAsObservable`      |                                                                                                                                                   |
| [Closed](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.form.closed)                               | `ClosedAsObservable`                   | [Closed is obsoleted at NET10_0_OR_GREATER](https://learn.microsoft.com/dotnet/core/compatibility/windows-forms/10.0/obsolete-apis#new-behavior)  |
| [Closing](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.form.closing)                             | `ClosingAsObservable`                  | [Closing is obsoleted at NET10_0_OR_GREATER](https://learn.microsoft.com/dotnet/core/compatibility/windows-forms/10.0/obsolete-apis#new-behavior) |
| [Deactivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.deactivate)                             | `DeactivateAsObservable`               |                                                                                                                                                   |
| [DpiChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.dpichanged)                             | `DpiChangedAsObservable`               |                                                                                                                                                   |
| [FormClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formclosed)                             | `FormClosedAsObservable`               |                                                                                                                                                   |
| [FormClosing](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.formclosing)                           | `FormClosingAsObservable`              |                                                                                                                                                   |
| [HelpButtonClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.helpbuttonclicked)               | `HelpButtonClickedAsObservable`        |                                                                                                                                                   |
| [InputLanguageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.inputlanguagechanged)         | `InputLanguageChangedAsObservable`     |                                                                                                                                                   |
| [InputLanguageChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.inputlanguagechanging)       | `InputLanguageChangingAsObservable`    |                                                                                                                                                   |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.load)                                         | `LoadAsObservable`                     |                                                                                                                                                   |
| [MaximizedBoundsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.maximizedboundschanged)     | `MaximizedBoundsChangedAsObservable`   |                                                                                                                                                   |
| [MaximumSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.maximumsizechanged)             | `MaximumSizeChangedAsObservable`       |                                                                                                                                                   |
| [MdiChildActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.mdichildactivate)                 | `MdiChildActivateAsObservable`         |                                                                                                                                                   |
| [MenuComplete](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.menucomplete)                         | `MenuCompleteAsObservable`             |                                                                                                                                                   |
| [MenuStart](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.menustart)                               | `MenuStartAsObservable`                |                                                                                                                                                   |
| [MinimumSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.minimumsizechanged)             | `MinimumSizeChangedAsObservable`       |                                                                                                                                                   |
| [ResizeBegin](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.resizebegin)                           | `ResizeBeginAsObservable`              |                                                                                                                                                   |
| [ResizeEnd](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.resizeend)                               | `ResizeEndAsObservable`                |                                                                                                                                                   |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |                                                                                                                                                   |
| [Shown](https://learn.microsoft.com/dotnet/api/system.windows.forms.form.shown)                                       | `ShownAsObservable`                    |                                                                                                                                                   |

### [GroupBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox)
Extensions implement at GroupBoxR3Extends.

| Event                                                                                                     | AsObservable method            |
| --------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.autosizechanged)   | `AutoSizeChangedAsObservable`  |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.click)                       | `ClickAsObservable`            |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.doubleclick)           | `DoubleClickAsObservable`      |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.keydown)                   | `KeyDownAsObservable`          |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.keypress)                 | `KeyPressAsObservable`         |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.keyup)                       | `KeyUpAsObservable`            |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mouseclick)             | `MouseClickAsObservable`       |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mousedoubleclick) | `MouseDoubleClickAsObservable` |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mousedown)               | `MouseDownAsObservable`        |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mouseenter)             | `MouseEnterAsObservable`       |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mouseleave)             | `MouseLeaveAsObservable`       |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mousemove)               | `MouseMoveAsObservable`        |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.mouseup)                   | `MouseUpAsObservable`          |
| [TabStopChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.groupbox.tabstopchanged)     | `TabStopChangedAsObservable`   |

### [HtmlDocument](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument)
Extensions implement at HtmlDocumentR3Extends.

| Event                                                                                                             | AsObservable method              |
| ----------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.click)                           | `ClickAsObservable`              |
| [ContextMenuShowing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.contextmenushowing) | `ContextMenuShowingAsObservable` |
| [Focusing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.focusing)                     | `FocusingAsObservable`           |
| [LosingFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.losingfocus)               | `LosingFocusAsObservable`        |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mousedown)                   | `MouseDownAsObservable`          |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseleave)                 | `MouseLeaveAsObservable`         |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mousemove)                   | `MouseMoveAsObservable`          |
| [MouseOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseover)                   | `MouseOverAsObservable`          |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.mouseup)                       | `MouseUpAsObservable`            |
| [Stop](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmldocument.stop)                             | `StopAsObservable`               |

### [HtmlElement](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement)
Extensions implement at HtmlElementR3Extends.

| Event                                                                                              | AsObservable method       |
| -------------------------------------------------------------------------------------------------- | ------------------------- |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.click)             | `ClickAsObservable`       |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.doubleclick) | `DoubleClickAsObservable` |
| [Drag](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.drag)               | `DragAsObservable`        |
| [DragEnd](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragend)         | `DragEndAsObservable`     |
| [DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragleave)     | `DragLeaveAsObservable`   |
| [DragOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.dragover)       | `DragOverAsObservable`    |
| [Focusing](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.focusing)       | `FocusingAsObservable`    |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.gotfocus)       | `GotFocusAsObservable`    |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keydown)         | `KeyDownAsObservable`     |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keypress)       | `KeyPressAsObservable`    |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.keyup)             | `KeyUpAsObservable`       |
| [LosingFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.losingfocus) | `LosingFocusAsObservable` |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.lostfocus)     | `LostFocusAsObservable`   |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mousedown)     | `MouseDownAsObservable`   |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseenter)   | `MouseEnterAsObservable`  |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseleave)   | `MouseLeaveAsObservable`  |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mousemove)     | `MouseMoveAsObservable`   |
| [MouseOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseover)     | `MouseOverAsObservable`   |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlelement.mouseup)         | `MouseUpAsObservable`     |

### [HtmlWindow](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow)
Extensions implement at HtmlWindowR3Extends.

| Event                                                                                         | AsObservable method     |
| --------------------------------------------------------------------------------------------- | ----------------------- |
| [Error](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.error)         | `ErrorAsObservable`     |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.gotfocus)   | `GotFocusAsObservable`  |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.load)           | `LoadAsObservable`      |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.lostfocus) | `LostFocusAsObservable` |
| [Resize](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.resize)       | `ResizeAsObservable`    |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.scroll)       | `ScrollAsObservable`    |
| [Unload](https://learn.microsoft.com/dotnet/api/system.windows.forms.htmlwindow.unload)       | `UnloadAsObservable`    |

### [ImageList](https://learn.microsoft.com/dotnet/api/system.windows.forms.imagelist)
Extensions implement at ImageListR3Extends.

| Event                                                                                                  | AsObservable method          |
| ------------------------------------------------------------------------------------------------------ | ---------------------------- |
| [RecreateHandle](https://learn.microsoft.com/dotnet/api/system.windows.forms.imagelist.recreatehandle) | `RecreateHandleAsObservable` |

### [Label](https://learn.microsoft.com/dotnet/api/system.windows.forms.label)
Extensions implement at LabelR3Extends.

| Event                                                                                                  | AsObservable method            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------ |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.label.autosizechanged)   | `AutoSizeChangedAsObservable`  |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.label.textalignchanged) | `TextAlignChangedAsObservable` |

### [LinkLabel](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel)
Extensions implement at LinkLabelR3Extends.

| Event                                                                                                  | AsObservable method          |
| ------------------------------------------------------------------------------------------------------ | ---------------------------- |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel.linkclicked)       | `LinkClickedAsObservable`    |
| [TabStopChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.linklabel.tabstopchanged) | `TabStopChangedAsObservable` |

### [ListBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox)
Extensions implement at ListBoxR3Extends.

| Event                                                                                                            | AsObservable method                |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.click)                               | `ClickAsObservable`                |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.drawitem)                         | `DrawItemAsObservable`             |
| [MeasureItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.measureitem)                   | `MeasureItemAsObservable`          |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.mouseclick)                     | `MouseClickAsObservable`           |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.selectedindexchanged) | `SelectedIndexChangedAsObservable` |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listbox.textchanged)                   | `TextChangedAsObservable`          |

### [ListControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol)
Extensions implement at ListControlR3Extends.

| Event                                                                                                                        | AsObservable method                    |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [DataSourceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.datasourcechanged)               | `DataSourceChangedAsObservable`        |
| [DisplayMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.displaymemberchanged)         | `DisplayMemberChangedAsObservable`     |
| [Format](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.format)                                     | `FormatAsObservable`                   |
| [FormatInfoChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.formatinfochanged)               | `FormatInfoChangedAsObservable`        |
| [FormatStringChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.formatstringchanged)           | `FormatStringChangedAsObservable`      |
| [FormattingEnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.formattingenabledchanged) | `FormattingEnabledChangedAsObservable` |
| [SelectedValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.selectedvaluechanged)         | `SelectedValueChangedAsObservable`     |
| [ValueMemberChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listcontrol.valuememberchanged)             | `ValueMemberChangedAsObservable`       |

### [ListView](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview)
Extensions implement at ListControlR3Extends.

| Event                                                                                                                                       | AsObservable method                             | Memo                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [AfterLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.afterlabeledit)                                       | `AfterLabelEditAsObservable`                    |                                                                                                            |
| [BeforeLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.beforelabeledit)                                     | `BeforeLabelEditAsObservable`                   |                                                                                                            |
| [CacheVirtualItems](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.cachevirtualitems)                                 | `CacheVirtualItemsAsObservable`                 |                                                                                                            |
| [ColumnClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnclick)                                             | `ColumnClickAsObservable`                       |                                                                                                            |
| [ColumnReordered](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnreordered)                                     | `ColumnReorderedAsObservable`                   |                                                                                                            |
| [ColumnWidthChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnwidthchanged)                               | `ColumnWidthChangedAsObservable`                |                                                                                                            |
| [ColumnWidthChanging](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.columnwidthchanging)                             | `ColumnWidthChangingAsObservable`               |                                                                                                            |
| [DrawColumnHeader](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawcolumnheader)                                   | `DrawColumnHeaderAsObservable`                  |                                                                                                            |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawitem)                                                   | `DrawItemAsObservable`                          |                                                                                                            |
| [DrawSubItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.drawsubitem)                                             | `DrawSubItemAsObservable`                       |                                                                                                            |
| [GroupCollapsedStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.groupcollapsedstatechanged)               | `GroupCollapsedStateChangedAsObservable`        | [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#enhanced-controls) |
| [GroupTaskLinkClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.grouptasklinkclick)                               | `GroupTaskLinkClickAsObservable`                | [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#enhanced-controls) |
| [ItemActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemactivate)                                           | `ItemActivateAsObservable`                      |                                                                                                            |
| [ItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemcheck)                                                 | `ItemCheckAsObservable`                         |                                                                                                            |
| [ItemChecked](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemchecked)                                             | `ItemCheckedAsObservable`                       |                                                                                                            |
| [ItemDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemdrag)                                                   | `ItemDragAsObservable`                          |                                                                                                            |
| [ItemMouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemmousehover)                                       | `ItemMouseHoverAsObservable`                    |                                                                                                            |
| [ItemSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.itemselectionchanged)                           | `ItemSelectionChangedAsObservable`              |                                                                                                            |
| [RetrieveVirtualItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.retrievevirtualitem)                             | `RetrieveVirtualItemAsObservable`               |                                                                                                            |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.righttoleftlayoutchanged)                   | `RightToLeftLayoutChangedAsObservable`          |                                                                                                            |
| [SearchForVirtualItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.searchforvirtualitem)                           | `SearchForVirtualItemAsObservable`              |                                                                                                            |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.selectedindexchanged)                           | `SelectedIndexChangedAsObservable`              |                                                                                                            |
| [VirtualItemsSelectionRangeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.listview.virtualitemsselectionrangechanged) | `VirtualItemsSelectionRangeChangedAsObservable` |                                                                                                            |

### [MaskedTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox)
Extensions implement at MaskedTextBoxR3Extends.

| Event                                                                                                                        | AsObservable method                   |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [IsOverwriteModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.isoverwritemodechanged)   | `IsOverwriteModeChangedAsObservable`  |
| [MaskChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.maskchanged)                         | `MaskChangedAsObservable`             |
| [MaskInputRejected](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.maskinputrejected)             | `MaskInputRejectedAsObservable`       |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.textalignchanged)               | `TextAlignChangedAsObservable`        |
| [TypeValidationCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.maskedtextbox.typevalidationcompleted) | `TypeValidationCompletedAsObservable` |

### [MenuStrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip)
Extensions implement at MenuStripR3Extends.

| Event                                                                                                  | AsObservable method          |
| ------------------------------------------------------------------------------------------------------ | ---------------------------- |
| [MenuActivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip.menuactivate)     | `MenuActivateAsObservable`   |
| [MenuDeactivate](https://learn.microsoft.com/dotnet/api/system.windows.forms.menustrip.menudeactivate) | `MenuDeactivateAsObservable` |

### [MonthCalendar](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar)
Extensions implement at MonthCalendarR3Extends.

| Event                                                                                                                          | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| [DateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.datechanged)                           | `DateChangedAsObservable`              |
| [DateSelected](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.dateselected)                         | `DateSelectedAsObservable`             |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.monthcalendar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |

### [NotifyIcon](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon)
Extensions implement at NotifyIconR3Extends.

| Event                                                                                                         | AsObservable method             |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [BalloonTipClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipclicked) | `BalloonTipClickedAsObservable` |
| [BalloonTipClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipclosed)   | `BalloonTipClosedAsObservable`  |
| [BalloonTipShown](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.balloontipshown)     | `BalloonTipShownAsObservable`   |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.click)                         | `ClickAsObservable`             |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.doubleclick)             | `DoubleClickAsObservable`       |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mouseclick)               | `MouseClickAsObservable`        |
| [MouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousedoubleclick)   | `MouseDoubleClickAsObservable`  |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousedown)                 | `MouseDownAsObservable`         |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mousemove)                 | `MouseMoveAsObservable`         |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.notifyicon.mouseup)                     | `MouseUpAsObservable`           |

### [NumericUpDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown)
Extensions implement at NumericUpDownR3Extends.

| Event                                                                                                  | AsObservable method        | Memo |
| ------------------------------------------------------------------------------------------------------ | -------------------------- | ---- |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown.textchanged)   | `TextChangedAsObservable`  |      |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.numericupdown.valuechanged) | `ValueChangedAsObservable` |      |

### [OpenFileDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.openfiledialog)
Extensions implement at OpenFileDialogR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [Panel](https://learn.microsoft.com/dotnet/api/system.windows.forms.panel)
Extensions implement at PanelR3Extends.

| Event                                                                                                | AsObservable method           |
| ---------------------------------------------------------------------------------------------------- | ----------------------------- |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.panel.autosizechanged) | `AutoSizeChangedAsObservable` |

### [PictureBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox)
Extensions implement at PictureBoxR3Extends.

| Event                                                                                                             | AsObservable method               |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [LoadCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.loadcompleted)             | `LoadCompletedAsObservable`       |
| [LoadProgressChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.loadprogresschanged) | `LoadProgressChangedAsObservable` |
| [SizeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.picturebox.sizemodechanged)         | `SizeModeChangedAsObservable`     |

### [PrintPreviewControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.printpreviewcontrol)
Extensions implement at PrintPreviewControlR3Extends.

| Event                                                                                                                | AsObservable method            |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [StartPageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.printpreviewcontrol.startpagechanged) | `StartPageChangedAsObservable` |

### [PrintPreviewDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.printpreviewdialog)
Extensions implement at PrintPreviewDialogR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [ProgressBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.progressbar)
Extensions implement at ProgressBarR3Extends.

| Event                                                                                                                        | AsObservable method                    |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.progressbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |

### [PropertyGrid](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid)
Extensions implement at PropertyGridR3Extends.

| Event                                                                                                                       | AsObservable method                   |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.keydown)                                 | `KeyDownAsObservable`                 |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.keypress)                               | `KeyPressAsObservable`                |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.keyup)                                     | `KeyUpAsObservable`                   |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.mousedown)                             | `MouseDownAsObservable`               |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.mouseenter)                           | `MouseEnterAsObservable`              |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.mouseleave)                           | `MouseLeaveAsObservable`              |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.mousemove)                             | `MouseMoveAsObservable`               |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.mouseup)                                 | `MouseUpAsObservable`                 |
| [PropertySortChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertysortchanged)         | `PropertySortChangedAsObservable`     |
| [PropertyTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertytabchanged)           | `PropertyTabChangedAsObservable`      |
| [PropertyValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.propertyvaluechanged)       | `PropertyValueChangedAsObservable`    |
| [SelectedGridItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.selectedgriditemchanged) | `SelectedGridItemChangedAsObservable` |
| [SelectedObjectsChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.selectedobjectschanged)   | `SelectedObjectsChangedAsObservable`  |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.propertygrid.textchanged)                         | `TextChangedAsObservable`             |

### [RadioButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton)
Extensions implement at RadioButtonR3Extends.

| Event                                                                                                          | AsObservable method             |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [AppearanceChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton.appearancechanged) | `AppearanceChangedAsObservable` |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.radiobutton.checkedchanged)       | `CheckedChangedAsObservable`    |

### [RichTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox)
Extensions implement at RadioButtonR3Extends.

| Event                                                                                                      | AsObservable method           |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [ContentsResized](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.contentsresized) | `ContentsResizedAsObservable` |
| [DragDrop](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.dragdrop)               | `DragDropAsObservable`        |
| [DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.dragenter)             | `DragEnterAsObservable`       |
| [HScroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.hscroll)                 | `HScrollAsObservable`         |
| [ImeChange](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.imechange)             | `ImeChangeAsObservable`       |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.linkclicked)         | `LinkClickedAsObservable`     |
| [Protected](https://learn.microsoft.com/dotnet/api/system.windows.forms.richtextbox.protected)             | `ProtectedAsObservable`       |

### [SaveFileDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.savefiledialog)
Extensions implement at SaveFileDialogR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [ScrollBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar)
Extensions implement at ScrollBarR3Extends.

| Event                                                                                              | AsObservable method        |
| -------------------------------------------------------------------------------------------------- | -------------------------- |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar.scroll)             | `ScrollAsObservable`       |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollbar.valuechanged) | `ValueChangedAsObservable` |

### [ScrollableControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollablecontrol)
Extensions implement at ScrollableControlR3Extends.

| Event                                                                                          | AsObservable method  |
| ---------------------------------------------------------------------------------------------- | -------------------- |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.scrollablecontrol.scroll) | `ScrollAsObservable` |

### [SplitContainer](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer)
Extensions implement at SplitContainerR3Extends.

| Event                                                                                                                       | AsObservable method                  |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.backgroundimagechanged) | `BackgroundImageChangedAsObservable` |
| [SplitterMoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.splittermoved)                   | `SplitterMovedAsObservable`          |
| [SplitterMoving](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitcontainer.splittermoving)                 | `SplitterMovingAsObservable`         |

### [SplitterPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitterpanel)
Extensions implement at SplitterPanelR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [Splitter](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter)
Extensions implement at SplitterR3Extends.

| Event                                                                                                 | AsObservable method          |
| ----------------------------------------------------------------------------------------------------- | ---------------------------- |
| [SplitterMoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter.splittermoved)   | `SplitterMovedAsObservable`  |
| [SplitterMoving](https://learn.microsoft.com/dotnet/api/system.windows.forms.splitter.splittermoving) | `SplitterMovingAsObservable` |

### [StatusStrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.statusstrip)
Extensions implement at StatusStripR3Extends.

| Event                                                                                                    | AsObservable method          |
| -------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [PaddingChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.statusstrip.paddingchanged) | `PaddingChangedAsObservable` |

### [TabControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol)
Extensions implement at TabControlR3Extends.

| Event                                                                                                                       | AsObservable method                    |
| --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [Deselected](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.deselected)                             | `DeselectedAsObservable`               |
| [Deselecting](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.deselecting)                           | `DeselectingAsObservable`              |
| [DrawItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.drawitem)                                 | `DrawItemAsObservable`                 |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |
| [Selected](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selected)                                 | `SelectedAsObservable`                 |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selectedindexchanged)         | `SelectedIndexChangedAsObservable`     |
| [Selecting](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabcontrol.selecting)                               | `SelectingAsObservable`                |

### [TabPage](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabpage)
Extensions implement at TabPageR3Extends.

| Event                                                                                          | AsObservable method       |
| ---------------------------------------------------------------------------------------------- | ------------------------- |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.tabpage.textchanged) | `TextChangedAsObservable` |

### [TableLayoutPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.tablelayoutpanel)
Extensions implement at TableLayoutPanelR3Extends.

| Event                                                                                               | AsObservable method     |
| --------------------------------------------------------------------------------------------------- | ----------------------- |
| [CellPaint](https://learn.microsoft.com/dotnet/api/system.windows.forms.tablelayoutpanel.cellpaint) | `CellPaintAsObservable` |

### [TaskDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialog)
Extensions implement at TaskDialogR3Extends.
> [!CAUTION] 
> [TaskDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialog) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [TaskDialogButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogbutton)
Extensions implement at TaskDialogButtonR3Extends.
> [!CAUTION] 
> [TaskDialogButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogbutton) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event                                                                                       | AsObservable method |
| ------------------------------------------------------------------------------------------- | ------------------- |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogbutton.click) | `ClickAsObervable`  |

### [TaskDialogControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogcontrol)
Extensions implement at TaskDialogControlR3Extends.
> [!CAUTION] 
> [TaskDialogControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogcontrol) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [TaskDialogExpander](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogexpander)
Extensions implement at TaskDialogExpanderR3Extends.
> [!CAUTION] 
> [TaskDialogExpander](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogexpander) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event                                                                                                             | AsObservable method           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [ExpandedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogexpander.expandedchanged) | `ExpandedChangedAsObservable` |

### [TaskDialogPage](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage)
Extensions implement at TaskDialogPageR3Extends.
> [!CAUTION] 
> [TaskDialogPage](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event                                                                                                 | AsObservable method       | Memo                                                                                                        |
| ----------------------------------------------------------------------------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [Created](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.created)         | `CreatedAsObservable`     |                                                                                                             |
| [Destroyed](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.destroyed)     | `DestroyedAsObservable`   |                                                                                                             |
| [HelpRequest](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.helprequest) | `HelpRequestAsObservable` |                                                                                                             |
| [LinkClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.linkclicked) | `LinkClickedAsObservable` | [NET8_0_OR_GREATER](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogpage.linkclicked) |

### [TaskDialogRadioButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogradiobutton)
Extensions implement at TaskDialogExpanderR3Extends.
> [!CAUTION] 
> [TaskDialogRadioButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogradiobutton) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event                                                                                                              | AsObservable method          |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------------- |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogradiobutton.checkedchanged) | `CheckedChangedAsObservable` |

### [TaskDialogVerificationCheckBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogverificationcheckbox)
Extensions implement at TaskDialogExpanderR3Extends.
> [!CAUTION] 
> [TaskDialogVerificationCheckBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogverificationcheckbox) enabled at [NET5_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net50#new-controls).

| Event                                                                                                                       | AsObservable method          |
| --------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.taskdialogverificationcheckbox.checkedchanged) | `CheckedChangedAsObservable` |

### [TextBoxBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase)
Extensions implement at TextBoxBaseR3Extends.

| Event                                                                                                                | AsObservable method                |
| -------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| [AcceptsTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.acceptstabchanged)       | `AcceptsTabChangedAsObservable`    |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.borderstylechanged)     | `BorderStyleChangedAsObservable`   |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.click)                               | `ClickAsObservable`                |
| [HideSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.hideselectionchanged) | `HideSelectionChangedAsObservable` |
| [ModifiedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.modifiedchanged)           | `ModifiedChangedAsObservable`      |
| [MouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.mouseclick)                     | `MouseClickAsObservable`           |
| [MultilineChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.multilinechanged)         | `MultilineChangedAsObservable`     |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textboxbase.readonlychanged)           | `ReadOnlyChangedAsObservable`      |

### [TextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.textbox)
Extensions implement at TextBoxR3Extends.

| Event                                                                                                    | AsObservable method            |
| -------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [TextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.textbox.textalignchanged) | `TextAlignChangedAsObservable` |

### [ThreadExceptionDialog](https://learn.microsoft.com/dotnet/api/system.windows.forms.threadexceptiondialog)
Extensions implement at ThreadExceptionDialogR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [Timer](https://learn.microsoft.com/dotnet/api/system.windows.forms.timer)
Extensions implement at TimerR3Extends.

| Event                                                                          | AsObservable method |
| ------------------------------------------------------------------------------ | ------------------- |
| [Tick](https://learn.microsoft.com/dotnet/api/system.windows.forms.timer.tick) | `TickAsObservable`  |

### [ToolStripButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton)
Extensions implement at ToolStripButtonR3Extends.

| Event                                                                                                              | AsObservable method             |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------- |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton.checkstatechanged) | `CheckStateChangedAsObservable` |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripbutton.checkedchanged)       | `CheckedChangedAsObservable`    |

### [ToolStripComboBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox)
Extensions implement at ToolStripComboBoxR3Extends.

| Event                                                                                                                      | AsObservable method                |
| -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| [DropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdown)                         | `DropDownAsObservable`             |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdownclosed)             | `DropDownClosedAsObservable`       |
| [DropDownStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.dropdownstylechanged) | `DropDownStyleChangedAsObservable` |
| [SelectedIndexChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.selectedindexchanged) | `SelectedIndexChangedAsObservable` |
| [TextUpdate](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcombobox.textupdate)                     | `TextUpdateAsObservable`           |

### [ToolStripContainer](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontainer)
Extensions implement at ToolStripContainerR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [ToolStripControlHost](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost)
Extensions implement at ToolStripControlHostR3Extends.

| Event                                                                                                     | AsObservable method      |
| --------------------------------------------------------------------------------------------------------- | ------------------------ |
| [Enter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.enter)           | `EnterAsObservable`      |
| [GotFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.gotfocus)     | `GotFocusAsObservable`   |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keydown)       | `KeyDownAsObservable`    |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keypress)     | `KeyPressAsObservable`   |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.keyup)           | `KeyUpAsObservable`      |
| [Leave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.leave)           | `LeaveAsObservable`      |
| [LostFocus](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.lostfocus)   | `LostFocusAsObservable`  |
| [Validated](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.validated)   | `ValidatedAsObservable`  |
| [Validating](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripcontrolhost.validating) | `ValidatingAsObservable` |

### [ToolStripDropDownButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownbutton)
Extensions implement at ToolStripDropDownButtonR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [ToolStripDropDownItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem)
Extensions implement at ToolStripDropDownItemR3Extends.

| Event                                                                                                                        | AsObservable method               |
| ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| [DropDownClosed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownclosed)           | `DropDownClosedAsObservable`      |
| [DropDownItemClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownitemclicked) | `DropDownItemClickedAsObservable` |
| [DropDownOpened](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownopened)           | `DropDownOpenedAsObservable`      |
| [DropDownOpening](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdownitem.dropdownopening)         | `DropDownOpeningAsObservable`     |

### [ToolStripDropDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown)
Extensions implement at ToolStripDropDownR3Extends.

| Event                                                                                                                                      | AsObservable method                        |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.backgroundimagechanged)             | `BackgroundImageChangedAsObservable`       |
| [BackgroundImageLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.backgroundimagelayoutchanged) | `BackgroundImageLayoutChangedAsObservable` |
| [BindingContextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.bindingcontextchanged)               | `BindingContextChangedAsObservable`        |
| [ChangeUICues](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.changeuicues)                                 | `ChangeUICuesAsObservable`                 |
| [Closed](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.closed)                                             | `ClosedAsObservable`                       |
| [Closing](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.closing)                                           | `ClosingAsObservable`                      |
| [ContextMenuStripChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.contextmenustripchanged)           | `ContextMenuStripChangedAsObservable`      |
| [DockChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.dockchanged)                                   | `DockChangedAsObservable`                  |
| [Enter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.enter)                                               | `EnterAsObservable`                        |
| [FontChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.fontchanged)                                   | `FontChangedAsObservable`                  |
| [HelpRequested](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.helprequested)                               | `HelpRequestedAsObservable`                |
| [ImeModeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.imemodechanged)                             | `ImeModeChangedAsObservable`               |
| [KeyDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.keydown)                                           | `KeyDownAsObservable`                      |
| [KeyPress](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.keypress)                                         | `KeyPressAsObservable`                     |
| [KeyUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.keyup)                                               | `KeyUpAsObservable`                        |
| [Leave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.leave)                                               | `LeaveAsObservable`                        |
| [Opened](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.opened)                                             | `OpenedAsObservable`                       |
| [Opening](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.opening)                                           | `OpeningAsObservable`                      |
| [RegionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.regionchanged)                               | `RegionChangedAsObservable`                |
| [StyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripdropdown.stylechanged)                                 | `StyleChangedAsObservable`                 |

### [ToolStripItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem)
Extensions implement at ToolStripItemR3Extends.

| Event                                                                                                                          | AsObservable method                    | Memo                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [AvailableChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.availablechanged)                 | `AvailableChangedAsObservable`         |                                                                                                                            |
| [BackColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.backcolorchanged)                 | `BackColorChangedAsObservable`         |                                                                                                                            |
| [Click](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.click)                                       | `ClickAsObservable`                    |                                                                                                                            |
| [CommandCanExecuteChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandcanexecutechanged) | `CommandCanExecuteChangedAsObservable` | [NET7_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [CommandChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandchanged)                     | `CommandChangedAsObservable`           | [NET7_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [CommandParameterChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.commandparameterchanged)   | `CommandParameterChangedAsObservable`  | [NET7_0_OR_GREATER](https://learn.microsoft.com/dotnet/desktop/winforms/whats-new/net70#data-binding-improvements-preview) |
| [DisplayStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.displaystylechanged)           | `DisplayStyleChangedAsObservable`      |                                                                                                                            |
| [DoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.doubleclick)                           | `DoubleClickAsObservable`              |                                                                                                                            |
| [DragDrop](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.dragdrop)                                 | `DragDropAsObservable`                 |                                                                                                                            |
| [DragEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.dragenter)                               | `DragEnterAsObservable`                |                                                                                                                            |
| [DragLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.dragleave)                               | `DragLeaveAsObservable`                |                                                                                                                            |
| [DragOver](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.dragover)                                 | `DragOverAsObservable`                 |                                                                                                                            |
| [EnabledChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.enabledchanged)                     | `EnabledChangedAsObservable`           |                                                                                                                            |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.forecolorchanged)                 | `ForeColorChangedAsObservable`         |                                                                                                                            |
| [GiveFeedback](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.givefeedback)                         | `GiveFeedbackAsObservable`             |                                                                                                                            |
| [LocationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.locationchanged)                   | `LocationChangedAsObservable`          |                                                                                                                            |
| [MouseDown](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousedown)                               | `MouseDownAsObservable`                |                                                                                                                            |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseenter)                             | `MouseEnterAsObservable`               |                                                                                                                            |
| [MouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousehover)                             | `MouseHoverAsObservable`               |                                                                                                                            |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseleave)                             | `MouseLeaveAsObservable`               |                                                                                                                            |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mousemove)                               | `MouseMoveAsObservable`                |                                                                                                                            |
| [MouseUp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.mouseup)                                   | `MouseUpAsObservable`                  |                                                                                                                            |
| [OwnerChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.ownerchanged)                         | `OwnerChangedAsObservable`             |                                                                                                                            |
| [Paint](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.paint)                                       | `PaintAsObservable`                    |                                                                                                                            |
| [QueryAccessibilityHelp](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.queryaccessibilityhelp)     | `QueryAccessibilityHelpAsObservable`   |                                                                                                                            |
| [QueryContinueDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.querycontinuedrag)               | `QueryContinueDragAsObservable`        |                                                                                                                            |
| [RightToLeftChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.righttoleftchanged)             | `RightToLeftChangedAsObservable`       |                                                                                                                            |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.textchanged)                           | `TextChangedAsObservable`              |                                                                                                                            |
| [VisibleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripitem.visiblechanged)                     | `VisibleChangedAsObservable`           |                                                                                                                            |

### [ToolStripMenuItem](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem)
Extensions implement at ToolStripMenuItemR3Extends.

| Event                                                                                                                | AsObservable method             |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [CheckStateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem.checkstatechanged) | `CheckStateChangedAsObservable` |
| [CheckedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem.checkedchanged)       | `CheckedChangedAsObservable`    |

### [ToolStripPanel](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel)
Extensions implement at ToolStripPanelR3Extends.

| Event                                                                                                         | AsObservable method           |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel.autosizechanged) | `AutoSizeChangedAsObservable` |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrippanel.rendererchanged) | `RendererChangedAsObservable` |

### [ToolStripProgressBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripprogressbar)
Extensions implement at ToolStripProgressBarR3Extends.

| Event                                                                                                                                 | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripprogressbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |

### [ToolStrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip)
Extensions implement at ToolStripR3Extends.

| Event                                                                                                                    | AsObservable method                   |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.autosizechanged)                 | `AutoSizeChangedAsObservable`         |
| [BeginDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.begindrag)                             | `BeginDragAsObservable`               |
| [CausesValidationChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.causesvalidationchanged) | `CausesValidationChangedAsObservable` |
| [CursorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.cursorchanged)                     | `CursorChangedAsObservable`           |
| [EndDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.enddrag)                                 | `EndDragAsObservable`                 |
| [ForeColorChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.forecolorchanged)               | `ForeColorChangedAsObservable`        |
| [ItemAdded](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemadded)                             | `ItemAddedAsObservable`               |
| [ItemClicked](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemclicked)                         | `ItemClickedAsObservable`             |
| [ItemRemoved](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.itemremoved)                         | `ItemRemovedAsObservable`             |
| [LayoutCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.layoutcompleted)                 | `LayoutCompletedAsObservable`         |
| [LayoutStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.layoutstylechanged)           | `LayoutStyleChangedAsObservable`      |
| [PaintGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.paintgrip)                             | `PaintGripAsObservable`               |
| [RendererChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstrip.rendererchanged)                 | `RendererChangedAsObservable`         |

### [ToolStripRenderer](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer)
Extensions implement at ToolStripRendererR3Extends.

| Event                                                                                                                                                        | AsObservable method                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| [RenderArrow](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderarrow)                                                     | `RenderArrowAsObservable`                           |
| [RenderButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderbuttonbackground)                               | `RenderButtonBackgroundAsObservable`                |
| [RenderDropDownButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderdropdownbuttonbackground)               | `RenderDropDownButtonBackgroundAsObservable`        |
| [RenderGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendergrip)                                                       | `RenderGripAsObservable`                            |
| [RenderImageMargin](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderimagemargin)                                         | `RenderImageMarginAsObservable`                     |
| [RenderItemBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitembackground)                                   | `RenderItemBackgroundAsObservable`                  |
| [RenderItemCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemcheck)                                             | `RenderItemCheckAsObservable`                       |
| [RenderItemImage](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemimage)                                             | `RenderItemImageAsObservable`                       |
| [RenderItemText](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderitemtext)                                               | `RenderItemTextAsObservable`                        |
| [RenderLabelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderlabelbackground)                                 | `RenderLabelBackgroundAsObservable`                 |
| [RenderMenuItemBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendermenuitembackground)                           | `RenderMenuItemBackgroundAsObservable`              |
| [RenderOverflowButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderoverflowbuttonbackground)               | `RenderOverflowButtonBackgroundAsObservable`        |
| [RenderSeparator](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderseparator)                                             | `RenderSeparatorAsObservable`                       |
| [RenderSplitButtonBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendersplitbuttonbackground)                     | `RenderSplitButtonBackgroundAsObservable`           |
| [RenderStatusStripSizingGrip](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.renderstatusstripsizinggrip)                     | `RenderStatusStripSizingGripAsObservable`           |
| [RenderToolStripBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripbackground)                         | `RenderToolStripBackgroundAsObservable`             |
| [RenderToolStripBorder](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripborder)                                 | `RenderToolStripBorderAsObservable`                 |
| [RenderToolStripContentPanelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripcontentpanelbackground) | `RenderToolStripContentPanelBackgroundAsObservable` |
| [RenderToolStripPanelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstrippanelbackground)               | `RenderToolStripPanelBackgroundAsObservable`        |
| [RenderToolStripStatusLabelBackground](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriprenderer.rendertoolstripstatuslabelbackground)   | `RenderToolStripStatusLabelBackgroundAsObservable`  |

### [ToolStripSeparator](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripseparator)
Extensions implement at ToolStripSeparatorR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [ToolStripSplitButton](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton)
Extensions implement at ToolStripSplitButtonR3Extends.

| Event                                                                                                                     | AsObservable method              |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [ButtonClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.buttonclick)               | `ButtonClickAsObservable`        |
| [ButtonDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.buttondoubleclick)   | `ButtonDoubleClickAsObservable`  |
| [DefaultItemChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstripsplitbutton.defaultitemchanged) | `DefaultItemChangedAsObservable` |

### [ToolStripTextBox](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox)
Extensions implement at ToolStripTextBoxR3Extends.

| Event                                                                                                                           | AsObservable method                   |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [AcceptsTabChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.acceptstabchanged)             | `AcceptsTabChangedAsObservable`       |
| [BorderStyleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.borderstylechanged)           | `BorderStyleChangedAsObservable`      |
| [HideSelectionChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.hideselectionchanged)       | `HideSelectionChangedAsObservable`    |
| [ModifiedChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.modifiedchanged)                 | `ModifiedChangedAsObservable`         |
| [ReadOnlyChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.readonlychanged)                 | `ReadOnlyChangedAsObservable`         |
| [TextBoxTextAlignChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.toolstriptextbox.textboxtextalignchanged) | `TextBoxTextAlignChangedAsObservable` |

### [ToolTip](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip)
Extensions implement at ToolTipR3Extends.

| Event                                                                              | AsObservable method |
| ---------------------------------------------------------------------------------- | ------------------- |
| [Draw](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip.draw)   | `DrawAsObservable`  |
| [Popup](https://learn.microsoft.com/dotnet/api/system.windows.forms.tooltip.popup) | `PopupAsObservable` |

### [TrackBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar)
Extensions implement at TrackBarR3Extends.

| Event                                                                                                                     | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.autosizechanged)                   | `AutoSizeChangedAsObservable`          |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |
| [Scroll](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.scroll)                                     | `ScrollAsObservable`                   |
| [ValueChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.trackbar.valuechanged)                         | `ValueChangedAsObservable`             |

### [TreeView](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview)
Extensions implement at TreeViewR3Extends.

| Event                                                                                                                     | AsObservable method                    |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [AfterCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.aftercheck)                             | `AfterCheckAsObservable`               |
| [AfterCollapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.aftercollapse)                       | `AfterCollapseAsObservable`            |
| [AfterExpand](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterexpand)                           | `AfterExpandAsObservable`              |
| [AfterLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterlabeledit)                     | `AfterLabelEditAsObservable`           |
| [AfterSelect](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.afterselect)                           | `AfterSelectAsObservable`              |
| [BeforeCheck](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforecheck)                           | `BeforeCheckAsObservable`              |
| [BeforeCollapse](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforecollapse)                     | `BeforeCollapseAsObservable`           |
| [BeforeExpand](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforeexpand)                         | `BeforeExpandAsObservable`             |
| [BeforeLabelEdit](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforelabeledit)                   | `BeforeLabelEditAsObservable`          |
| [BeforeSelect](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.beforeselect)                         | `BeforeSelectAsObservable`             |
| [DrawNode](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.drawnode)                                 | `DrawNodeAsObservable`                 |
| [ItemDrag](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.itemdrag)                                 | `ItemDragAsObservable`                 |
| [NodeMouseClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemouseclick)                     | `NodeMouseClickAsObservable`           |
| [NodeMouseDoubleClick](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemousedoubleclick)         | `NodeMouseDoubleClickAsObservable`     |
| [NodeMouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.nodemousehover)                     | `NodeMouseHoverAsObservable`           |
| [RightToLeftLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.treeview.righttoleftlayoutchanged) | `RightToLeftLayoutChangedAsObservable` |

### [UpDownBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase)
Extensions implement at UpDownBaseR3Extends.

| Event                                                                                                                               | AsObservable method                        |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.autosizechanged)                           | `AutoSizeChangedAsObservable`              |
| [BackgroundImageChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.backgroundimagechanged)             | `BackgroundImageChangedAsObservable`       |
| [BackgroundImageLayoutChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.backgroundimagelayoutchanged) | `BackgroundImageLayoutChangedAsObservable` |
| [MouseEnter](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.mouseenter)                                     | `MouseEnterAsObservable`                   |
| [MouseHover](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.mousehover)                                     | `MouseHoverAsObservable`                   |
| [MouseLeave](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.mouseleave)                                     | `MouseLeaveAsObservable`                   |
| [MouseMove](https://learn.microsoft.com/dotnet/api/system.windows.forms.updownbase.mousemove)                                       | `MouseMoveAsObservable`                    |

### [UserControl](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol)
Extensions implement at UserControlR3Extends.

| Event                                                                                                              | AsObservable method               |
| ------------------------------------------------------------------------------------------------------------------ | --------------------------------- |
| [AutoSizeChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.autosizechanged)         | `AutoSizeChangedAsObservable`     |
| [AutoValidateChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.autovalidatechanged) | `AutoValidateChangedAsObservable` |
| [Load](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.load)                               | `LoadAsObservable`                |
| [TextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.usercontrol.textchanged)                 | `TextChangedAsObservable`         |

### [VScrollBar](https://learn.microsoft.com/dotnet/api/system.windows.forms.vscrollbar)
Extensions implement at VScrollBarR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [WebBrowserBase](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowserbase)
Extensions implement at WebBrowserBaseR3Extends.

| Event | AsObservable method |
| ----- | ------------------- |
| .     | .                   |

### [WebBrowser](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser)
Extensions implement at WebBrowserR3Extends.

| Event                                                                                                                   | AsObservable method                  |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| [CanGoBackChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.cangobackchanged)             | `CanGoBackChangedAsObservable`       |
| [CanGoForwardChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.cangoforwardchanged)       | `CanGoForwardChangedAsObservable`    |
| [DocumentCompleted](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.documentcompleted)           | `DocumentCompletedAsObservable`      |
| [DocumentTitleChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.documenttitlechanged)     | `DocumentTitleChangedAsObservable`   |
| [EncryptionLevelChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.encryptionlevelchanged) | `EncryptionLevelChangedAsObservable` |
| [FileDownload](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.filedownload)                     | `FileDownloadAsObservable`           |
| [Navigated](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.navigated)                           | `NavigatedAsObservable`              |
| [Navigating](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.navigating)                         | `NavigatingAsObservable`             |
| [NewWindow](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.newwindow)                           | `NewWindowAsObservable`              |
| [ProgressChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.progresschanged)               | `ProgressChangedAsObservable`        |
| [StatusTextChanged](https://learn.microsoft.com/dotnet/api/system.windows.forms.webbrowser.statustextchanged)           | `StatusTextChangedAsObservable`      |
