`import { RCThandler, Gesture, Camera, SideBySide, CameraElement} from "windows-skia";
 import Process from "windows-skia";

 export const App = () => {
   
   Process.bundle(RCThandler);
   Camera.boost(SideBySide);

   return(
     <CameraElement handler={Gesture.front} />
   )
 }
`